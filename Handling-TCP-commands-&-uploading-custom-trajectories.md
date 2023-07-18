The TCP connection
------------
The extension's `run` function listen for incoming TCP connections, and for each connected [client](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/A-TCP-Client:-Palko-Demo) start a task running the function `establish_drone_handler`:
```python
    async def establish_drone_handler(self, drone_stream: trio.SocketStream):
        # when a client is trying to connect (i.e. a script wants permission to give commands to a drone),
        # we must check what uavs are recognised by the server:
        uav_ids = list(self.app.object_registry.ids_by_type(CrazyflieUAV))
        # take away the ones that already have a handler
        taken_ids = [handler.uav.id for handler in self.drone_handlers]
        # and what's left is the drones up for grabs
        available_ids = [drone_id for drone_id in uav_ids if drone_id not in taken_ids]
        if len(available_ids) != 0:  # if there are free drones, tell the user
            self.log.info(f"TCP connection made. Valid drone IDs: {uav_ids}. "
                          f"Of these the following are not yet taken: {available_ids}")
            request = await drone_stream.receive_some()
            request = request.decode('utf-8')
            # The client will send a request for a drone handler beginning with REQ_, i.e.: REQ_06
            if 'REQ_' in request:
                requested_id = request.split('REQ_')[1]
            else:
                self.log.warning(f"Wrong request.")
                await drone_stream.send_all(b'ACK_00')
            try:
                uav: CrazyflieUAV = self.app.object_registry.find_by_id(requested_id)
                handler = DroneHandler(uav, drone_stream, self.log, self.configuration)
                self.drone_handlers.append(handler)
                self.log.info(f"Made handler for drone {requested_id}. "
                              f"Currently we have handlers for the following drones: "
                              f"{[handler.uav.id for handler in self.drone_handlers]}")
                await handler.define_hover()
                acknowledgement = f"ACK_{requested_id}"
                await drone_stream.send_all(acknowledgement.encode('utf-8'))
                await handler.listen()
                self.drone_handlers = [drone_handler for drone_handler in self.drone_handlers
                                       if drone_handler.uav.id != handler.uav.id]
                self.log.info(f"Removing handler for drone {handler.uav.id}. Remaining handlers:"
                              f"{[drone_handler.uav.id for drone_handler in self.drone_handlers]}")
            except KeyError:
                self.log.warning(f"UAV by ID {requested_id} is not found in the client registry.")
                await drone_stream.send_all(b'ACK_00')
        else:  # if there aren't any drones left, tell them that
            self.log.warning(f"All drone IDs are accounted for.")
            await drone_stream.send_all(b'ACK_00')
```
This function is meant to create a DroneHandler object, which is responsible for all TCP communication with the client for a given drone. It has a client-side 'partner' function:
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
```
When a TCP socket connection is made, the client sends a request for a handler for its associated drone. The server checks the available IDs and if the drone is in its object registry, but has not had a handler designated yet, it does so and sends an acknowledgement back. If any issues occur, the server sends an acknowledgement with the ID '00' instead to indicate that a drone handler couldn't be made.

The DroneHandler's functionality
------------------------------------
The DroneHandler's main responsibility is to listen on its associated port for commands to send to its supervised drone:
```python
    async def listen(self):
        while True:
            if not self.transmission_active:
                try:
                    self.stream_data: bytes = await self.stream.receive_some()
                    if not self.stream_data:
                        break
                    cmd, arg = self.parse(self.stream_data)
                    if cmd == b'NO_CMDSTART':
                        self.log.info(f"Command for drone {self.uav.id} is missing standard CMDSTART")
                        break
                    elif cmd == b'WRONG_CMD':
                        self.log.info(f"Command for drone {self.uav.id} is not found in server side dictionary")
                        break
                    elif cmd is None:
                        self.log.warning(f"None-type command for drone {self.uav.id}")
                        break
                    else:
                        await self.command(cmd, arg)
                except Exception as exc:
                    self.log.warning(f"TCP handler for drone {self.uav.id} crashed: {exc!r}")
                    break
```
Each instance of `listen` will run in the nursery of the instance of `establish_drone_handler` that called it, meaning that while all sockets are being listened to at the same time, for each socket, commands are carried out sequentially.  

Incoming commands are parsed to separate the argument from the command. The commands known by the server are stored in the `tcp_command_dict` along with the information of whether they require an argument or not (for example, the command `takeoff` requires a height as its argument, but the command `land` doesn't).
The currently recognised commands are the following
- takeoff: takes off to a certain height if not airborne
- land: lands the drone if airborne
- hover: stops the current trajectory and initiates a hover if airborne by starting the 'fallback hover' trajectory, which was uploaded to the drone during the handler's initialization
- upload: writes a trajectory to the drone's trajectory memory
- starts: signals the drone to start traversing a previously uploaded trajectory

Once a command is successfully processed, an acknowledgement is sent to the client. It is the responsibility of the client to wait for this response and not send any new commands until the last one is acknowledged. The takeoff, hover, start and land commands are fairly simple, but the process of uploading a trajectory deserve an explanation. 

The process of uploading a trajectory
------------------------------------
There are two steps to uploading the trajectory to the drone: transmitting the trajectory to the extension from the client, and uploading it to the drone. The transmission is carried out by the `handle_transmission` function.
```python
    async def handle_transmission(self):
        self.log.info(f"drone{self.uav.id}: Transmission of trajectory started.")
        start_index = self.stream_data.find(b'{')
        # If the command was 'upload', then a json file must follow. If it doesn't (we can't find the beginning b'{'),
        # then the command or the file was corrupted.
        if start_index == -1:
            self.log.warning("Corrupted trajectory file.")
        else:
            self.traj = self.stream_data[start_index:]
            self.transmission_active = True  # signal we're in the middle of transmission
            while not self.traj.endswith(b'_EOF'):  # receive data until we see that the file has ended
                self.traj += await self.stream.receive_some()  # append the new data to the already received data
            self.traj = self.traj[:-len(b'_EOF')]  # once finished, remove the EOF indicator
            self.transmission_active = False  # then signal that the transmission has ended
            self.log.info(f"drone{self.uav.id}: Transmission of trajectory finished.")
```
Commands coming on the TCP port have a set construction: `b'CMDSTART_command_arg(optional)_EOF'`. When it comes to the upload command, in the argument's stead is the trajectory as if it were read from a json file. In the case of large trajectories, it is possible that the command gets split into two TCP messages. For this reason, in `handle_transmission`, the server keeps receiving data and appending it to the trajectory until it finds the required `b'_EOF'`. This is also the reason we don't just handle the trajectory as a regular argument: it may be split in the middle.

Once the transmission is complete, the trajectory is ready to be uploaded using the `write_safely` function. The drone's memory is partitioned so that we can upload a new trajectory while the current one is under way. The drone has 4096 bytes' worth of memory by default, although we may increase that to 8 kbytes instead. Any number of trajectories can be defined here, and given an ID with which they can be started. 
- We shall leave open the possibility for the show framework of the skybrush server to be utilized, for the ease of use it provides in the Skybrush Live, as well as its convenient gui. The show framework doesn't actually ask which trajectory the drone is traversing, meaning that it will handle the drone's error messages/emergency landings/low battery state/etc; without caring which trajectory we are using 'under the hood'. This means we can dispatch a takeoff trajectory via skybrush live and then switch over to our own trajectory using TCP commands.
- In the trajectory memory, two partitions are maintained for two separate trajectories. One is going to be the active trajectory we are traversing at a given moment in time, the other is the partition where we are uploading the new upcoming trajectory. This is to avoid writing the 'online' trajectory.
- In addition, two lightweight partitions shall be maintained:
   - One for the storing of the 'dummy' trajectory that we initially start the skybrush show with, and includes a takeoff segment
   - A fallback hover trajectory
- The size and address of these partitions is kept in skybrushd.jsonc. If the trajectory memory of the crazyflie is increased, the partitions ought to be modified to be up to date. The two larger partitions where the actual custom trajectories are going to be uploaded have IDs 2 and 3, so we can swap between them like so: `Active_traj_ID = 5 - Active_traj_ID`

To properly maintain these partitions, we only write to the drone's memory using the `write_safely` function, which returns a tuple signaling whether the writing was successful (did the trajectory fit into the intended partition), and where the trajectory begins in the memory:
```python
    async def write_safely(self, traj_id: int, handler, data) -> Tuple[bool, Union[int, None]]:
        # Function to upload trajectories to the drone while keeping each trajectory confined to its allotted partition.
        # Check the configuration: For a particular trajectory ID, what is the starting address of the allowed
        # partition, and what's its size? Return with info about whether the trajectory fits into the partition, and the
        # start address. This start address will be slightly different from the beginning of the partition, because the
        # data written to the partition will begin with the checksum, and only then does the trajectory data begin.
        start_addr = self.memory_partitions[traj_id]["start"]
        allowed_size = self.memory_partitions[traj_id]["size"]
        checksum_length = len(crc32(data))
        self.log.info(f"drone{self.uav.id}: Checksum length: {checksum_length}, data length: {len(data)}, allowed size: {allowed_size}")
        if (len(data) + checksum_length <= allowed_size) and traj_id != self.active_traj_ID:
            with trio.move_on_after(2.5):
                while True:
                    try:
                        checksum_length = await write_with_checksum(handler, start_addr, data, only_if_changed=True)
                        self.log.info(f"drone{self.uav.id}: Wrote trajectory to address {start_addr}")
                        return True, start_addr + checksum_length
                    except Exception as exc:
                        self.log.warning(f"drone{self.uav.id}: Couldn't write because of this exception: {exc!r}. "
                                         f"Trying again in 0.05 second.")
                        await sleep(0.05)
            self.log.warning(f"drone{self.uav.id}: Moved on after 2.5 second of trying to write trajectory. Landing.")

        return False, None
```
In addition to making sure that the trajectory is written to the proper spot, the function checks the trajectory's length as well. Occasionally, the function `write_with_checksum`, imported from the aiocflib package will throw a TimeoutError. In this case, we try to upload again, until we exceed 2.5 seconds, at which point the trajectory is considered corrupted, and the drone is made to land.