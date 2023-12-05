One of our main goals in designing the "aimotionlab" extension was to provide our own custom interface to the drones, in order to send commands from scripts without resorting to the use of Skybrush Live. For this reason the extension handles several TCP ports which can be used to communicate with the Skybrush server.
# Port features
The "aimotionlab" extension has a dictionary `port_features` which maps the port numbers to callables. The following piece of code listens for connections on the ports, and for each client, launches an instance of the corresponding callable (in the same nursery):
```python
for port, func in self.port_features.items():
    nursery.start_soon(partial(trio.serve_tcp, handler=func, port=port, handler_nursery=nursery))
```
## _broadcast
When preparing complicated demonstrations involving cars, drones, and simulations, several scripts have to communicate with one another. The simplest way to make this happen would be connecting each script that needs to communicate with each other, however, with scaling, that would result in a veritable spiderweb of TCP connections. Instead, whenever we want scripts to be able to communicate, they may connect to the same port, provided that it is a broadcast port, meaning its callable in `port_features` is `_broadcast`:
```python
async def _broadcast(self, stream: trio.SocketStream, *, port: int):
    self.streams[port].append(stream)
    while True:
        try:
            data = await stream.receive_some()
            if data:
                for target_stream in [other_stream for other_stream in self.streams[port] if other_stream != stream]:
                    await target_stream.send_all(data)
            else:
                break
        except trio.BrokenResourceError:
            break
    self.streams[port].remove(stream)
```
The extension has a dictionary where port numbers are mapped to lists of `trio.SocketStream` type objects. Whenever a client connects to a broadcast port, its stream object (which `trio.serve_tcp` creates automatically when launching the instance of the callable) is appended to the appropriate list. Should the client disconnect, the stream object is similarly removed. When data is received on this stream, it is automatically sent to all the other streams in the list. An added bonus is the ability to process the data, should we need to (this wouldn't be possible if the communication between the client scripts happened outside of the extension).
Put simply, every time a script sends data to a broadcast port, every other client connected also receives the data.

## establish_drone_handler
When a client script wants to communicate with actual drones, it needs to connect to a port which has the callable `establish_drone_handler`. When a client connects to such a port, this function handles the initialization of a `DroneHandler` object. The client is required to send a request to be granted a handler. The request should be a bytes-type object like so: `b'REQ_X'` where X is the ID of the drone. The extension then replies with an acknowledgement:
- If the drone already has a handler associated with it, is not in the client registry or the request couldn't be parsed into the pattern above, the acknowledgement will be `b'ACK_00'`, which signals failure to establish a handler
- If the drone is eligible for a handler, the acknowledgement will be `b'ACK_X'` in keeping with the request, and a `DroneHandler` will be appended to `drone_handlers`. In `establish_drone_handler`, the handler's `listen()` method runs in an infinite loop to listen for incoming messages as described in the next chapter. Should the connection with the client script break, `listen()` returns and the handler is removed from the list of handlers.

If a script connects to the appropriate IP and TCP Port and handles the request and acknowledgement messages correctly, it can be written in any language, and do any number of other tasks, since the only connection it has with the "aimotionlab" extension is through the standard TCP interface. An example of connecting to the port is as follows:
```python
async def establish_connection_with_handler(drone_id: str):
    drone_stream: trio.SocketStream = await trio.open_tcp_stream("127.0.0.1", PORT)
    await sleep(0.01)
    request = f"REQ_{drone_id}"
    print(f"Requesting handler for drone {drone_id}")
    await drone_stream.send_all(request.encode('utf-8'))
    acknowledgement: bytes = await drone_stream.receive_some()
    if acknowledgement.decode('utf-8') == f"ACK_{drone_id}":
        print(f"successfully created server-side handler for drone {drone_id}")
        return drone_stream
    else:
        return None

...

socket: trio.SocketStream = await establish_connection_with_handler(drone) # send drone commands on this socket
``` 

Note, that for each drone that we want to command, a separate client is connected to the port, and a `trio.SocketStream` is created. This means that the extension doesn't need to parse a client message to determine the drone it's directed at: each `DroneHandler` only receives messages meant for the drone it's responsible for.

## DroneHandler
The implementation of this class is found in src/flockwave/server/ext/aimotionlab/drone_handler.py. Inspecing the file, you will find a bit of [monkey patching](https://www.geeksforgeeks.org/monkey-patching-in-python-dynamic-behavior/). In order to change the timeout duration and number of attempts for a command before timeout, we replace the `MemoryHandlerBase._write_chunk` and `MemoryHandlerBase.write` methods with versions of the functions that take extra arguments for `timeout` and `attempts`. These are keyword only arguments, with default values set to the same values that correspond to the `timeout` and `attempts` values that these functions used before. This way, the rest of the Skybrush server won't notice the difference.

The `DroneHandler`'s main responsibility is to listen on its associated port for commands to send to its supervised drone:
```python
async def listen(self):
    while not self.crashed:
        if not self.transmission_active:
            try:
                self.stream_data: bytes = await self.stream.receive_some()
                if not self.stream_data:
                    break
                cmd, arg = self.parse(self.stream_data)
                if cmd == b'NO_CMDSTART':
                    self.print(f"Command is missing standard CMDSTART")
                    break
                elif cmd == b'WRONG_CMD':
                    self.print(f"Command is not found in server side dictionary")
                    break
                elif cmd is None:
                    self.warning(f"None-type command.")
                    break
                else:
                    await self.command(cmd, arg)
            except Exception as exc:
                self.warning(f"TCP handler crashed: {exc!r}")
                break
```
`listen` is called by `establish_drone_handler`, meaning that it will run in the same nursery as all the other TCP servers, and also that each instance of `listen` will run concurrently. However, on each port, the commands are received and carried out sequentially.
Incoming commands are parsed to separate the argument from the command. The commands recognized by the server are stored in the `tcp_command_dict` along with the information of whether they require an argument or not (for example, the command `takeoff` requires a height as its argument, but the command `land` doesn't). This means that if we want to implement a new command on the TCP stream, all we need to do is implement its function and add it to the `tcp_command_dict` dictionary. The currently recognised commands are the following:
- takeoff: takes off to a certain height if not airborne
- land: lands the drone if airborne
- hover: stops the current trajectory and initiates a hover if airborne by starting the 'fallback hover' trajectory, which was uploaded to the drone during the handler's initialization
- upload: writes a trajectory to the drone's trajectory memory
- start: signals the drone to start traversing a previously uploaded trajectory
- param: sets a parameter on the crazyflie. Its argument must look like this: `b'stabilizer.controller=1'`, i.e. paramgrp.param=value.

Once a command is successfully processed, an acknowledgement is sent to the client, which should wait for this response and not send any new commands until the last one is acknowledged. The takeoff, hover, start and land commands are fairly simple: 
1. As functions they take one argument, which will only be used by the appropriate commands (as described in `tcp_command_dict`).
2. They check whether the argument is sensible, if there is any. For example, the takeoff height may not be higher than the allowed maximum height (1.5m is set currently).
3. They check whether the command makes sense in the drone's current state. For example, a takeoff command may not be sent out to an airborne drone.
4. They call the appropriate function of the uav's [high level commander](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/sensor-to-control/commanders_setpoints/#high-level-commander). These functions only return after awaiting a response from the drone.
5. They send back an acknowledgement.

These steps can be seen in the code of `takeoff()`: 
```python
async def takeoff(self, arg: bytes):
    try:
        arg = float(arg)
        if arg < 0.1 or arg > 1.5:
            arg = 0.5
            self.warning(f"Takeoff height {arg}m is out of allowed range, taking off to 0.5m instead.")
        if self.uav._airborne:
            self.warning(f"Already airborne, takeoff command wasn't dispatched.")
            self.crashed = True
        else:
            await self.uav.takeoff(altitude=arg)
            self.print(f"Takeoff command dispatched, height={arg}")
            await self.stream.send_all(b'ACK')  # reply with an acknowledgement
    except ValueError:
        self.warning("Takeoff argument is not a float.")
        self.crashed = True
    except Exception as exc:
        self.warning(f"Couldn't take off because of this exception: {exc!r}. ")
        self.crashed = True
```
The process of uploading a trajectory is more complicated, and deserves an explanation.
## The process of uploading a trajectory
There are two steps to uploading the trajectory to the drone: transmitting the trajectory to the extension from the client, and uploading it to the drone. The transmission is carried out by the `handle_transmission` function:
```python
async def handle_transmission(self):
    self.print(f"Transmission of trajectory started.")
    start_index = self.stream_data.find(b'{')
    # If the command was 'upload', then a json file must follow. If it doesn't (we can't find the beginning b'{'),
    # then the command or the file was corrupted.
    if start_index == -1:
        self.warning("Corrupted trajectory file.")
    else:
        self.traj = self.stream_data[start_index:]
        self.transmission_active = True  # signal we're in the middle of transmission
        while not self.traj.endswith(b'_EOF'):  # receive data until we see that the file has ended
            self.traj += await self.stream.receive_some()  # append the new data to the already received data
        self.traj = self.traj[:-len(b'_EOF')]  # once finished, remove the EOF indicator
        self.transmission_active = False  # then signal that the transmission has ended
        self.print(f"Transmission of trajectory finished.")
```
Commands coming on the TCP port have a set construction: `b'CMDSTART_command_arg(optional)_EOF'`. The `parse()` method separated the command from the argument, and in `listen()` the appropriate function was called, with the appropriate argument. The argument, in the case of the upload command is the trajectory, in json format, as if in a [skyc file](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/Skyc-files). However, in the case of long trajectories, the command could be long enough to be transmitted in several TCP packets. For this reason, whenever we receive data on the TCP socket, we save if to `stream_data`. `handle_transmission` looks at the data we received, finds the start of the trajectory (marked by `b'{'`, since the trajectory is in json notation), and keeps accepting data on the stream until it finds the standard command closing `b'_EOF'` sequence. 

Once the transmission is complete, the trajectory is ready to be uploaded using the `write_safely` function:
```python
async def write_safely(self, traj_id: int, handler, data) -> Tuple[bool, Union[int, None]]:
    start_addr = self.memory_partitions[traj_id]["start"]
    allowed_size = self.memory_partitions[traj_id]["size"]
    checksum_length = len(crc32(data))
    self.print(f"Checksum length: {checksum_length}, data length: {len(data)}, allowed size: {allowed_size}")
    if (len(data) + checksum_length <= allowed_size) and traj_id != self.active_traj_ID:
        try:
            checksum_length = await write_with_checksum(handler, start_addr, data, only_if_changed=True, timeout=1.25, attempts=2)
            self.print(f"Wrote trajectory to address {start_addr}")
            return True, start_addr + checksum_length
        except Exception as exc:
            self.warning(f"Couldn't write because of this exception: {exc!r}.")
    return False, None
```
The drone's memory is partitioned so that we can upload a new trajectory while the current one is under way. The drone has 4096 bytes' worth of memory by default, although we have since increased it to 8 kbytes instead. Any number of trajectories can be defined here, and be given an ID with which they can be started. One of our aims with the "aimotionlab" extension was to be able to upload and start new trajectories while there is a trajectory being performed already. However, we must avoid writing the trajectory memory belonging to the trajectory in use. We do this in the following way:
- In the trajectory memory, two partitions are maintained for two separate trajectories. One is going to be the active trajectory we are traversing at a given moment in time, the other is the partition where we are uploading the new upcoming trajectory. This is to avoid writing the 'online' trajectory.
- In addition, two lightweight partitions shall be maintained: 
  - ID 0 is left empty, since this is the ID Skybrush Live uses. If we want to do a takeoff from a skyc file, and then later swap to a different ID, we can use ID 0 for this purpose.
  - ID 1 is where we may upload a hover trajectory. Curiously, there is no hover method in the Skybrush server's high level commander, so we do hovers by switching to ID 1.
- The size and address of these partitions is kept in skybrushd.jsonc, in a list of dictionaries. This list is loaded into `memory_partitions` from which we can read its size/address/etc, like so: `allowed_size = self.memory_partitions[traj_id]["size"]`. If the trajectory memory of the crazyflie is increased, the partitions ought to be modified to be up to date. It should be noted that due to the 4-byte alignment of the crazyflie's arm-cortex-M4 chip, the memory address where the trajectory is defined has to be divisible by 4. Other addresses may lead to a hardware error.

The `write_safely` function above makes sure that these partitions aren't violated. It checks whether we are trying to write to the currently active ID, whether the trajectory fits in the intended partition, and whether the writing was successful (it didn't time out). It returns a tuple of (bool, int) signaling the success of the operation, and the place in the trajectory memory where the trajectory begins. This place differs slightly from the place in memory indicated by the partition, as before the trajectory's data a crc is written. Before writing a new trajectory, the crc may be checked to see if there even is a need to write; we may have already uploaded the trajectory before.
After the trajectory has been written to the memory, it has to be _defined_. At this step, we should mention that there are two ways crazyflies can represent trajectories in their memory, as mentioned in the [crazyflie's firmware documentation](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/trajectory_formats/). Their encoding (POLY4D or COMPRESSED) should be in the dictionary into which the trajectory was parsed, else it's considered to be compressed. In the case of raw trajectories, their length (how many segments they consist of) also has to be given. Once the trajectory's raw data has been uploaded, and it's been defined, it is ready to be started with the start command, as either _relative_ (to the drone's current position) or _absolute_ (in the global coordinate frame used by the drones). This string (relative/absolute) is the argument of a start command. 
## Dummy Server & Client
In the [repository](https://github.com/AIMotionLab-SZTAKI/skybrush-server), you will find a Dummy Server, which you can run as a standalone python script. You can set what drones it should recognise, as if they were the actual drones in the real server's object registry. The Dummy Server handles the same ports as the real server, takes the same commands and replies with the same acknowledgements. You may use this server to test a script's communication before graduating to the actual server and real drones. Client/Client.py is a small example script that sends a few simple commands to drone "06". This script is meant to demonstrate how to connect to the TCP port and how to construct commands. If you would like to use it with the Dummy Server, make sure to set the `PORT` variable to the port number of the Dummy Server. For a more complex example, check out [Palkovits Máté's Demo](https://github.com/AIMotionLab-SZTAKI/Palko_Demo_v2).