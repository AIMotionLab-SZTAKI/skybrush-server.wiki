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
When a TCP socket connection is made, the client sends a request for a handler for its associated drone. The server checks the available IDs and if the drone is in its object registry, but has not had a handler designated yet, does so and sends an acknowledgement back. If at any issues occur, the server sends an acknowledgement with the ID '00' instead to indicate that a drone handler couldn't be made.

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

Incoming commands are parsed to separate the argument from the command. The commands known by the server are stored in the `tcp_command_dict` along the information of whether they require an argument or not (for example, the command `takeoff` requires a height as its argument, but the command `land` doesn't).
The currently recognised commands are the following
- takeoff: takes off to a certain height if not airborne
- land: lands the drone if airborne
- hover: stops the current trajectory and initiates a hover if airborne by starting the 'fallback hover' trajectory, which was uploaded to the drone during the handler's initialization
- upload: writes a trajectory to the drone's trajectory memory
- starts: signals the drone to start traversing a previously uploaded trajectory

The takeoff, hover, start and land commands are fairly simple, but the upload and start commands deserve an explanation. 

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


