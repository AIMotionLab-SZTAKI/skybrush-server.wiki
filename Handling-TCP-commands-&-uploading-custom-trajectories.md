The TCP connection
------------
The extension's `run` function listen for incoming TCP connections, and for each connected [client](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/A-TCP-Client:-Palko-Demo) start a task running the function `establish_drone_handler:
```python
await trio.serve_tcp(self.establish_drone_handler, TCP_PORT, handler_nursery=nursery)
....
 async def establish_drone_handler(self, drone_stream: trio.SocketStream):
        # when a client is trying to connect (i.e. a script wants permission to give commands to a drone),
        # we must check what uavs are recognised by the server:
        uav_ids = list(self.app.object_registry.ids_by_type(CrazyflieUAV))
        # take away the ones that already have a handler TODO: provide a way to relinquish command
        taken_ids = [handler.uav.id for handler in self.drone_handlers]
        # and what's left is the drones up for grabs
        available_ids = [drone_id for drone_id in uav_ids if drone_id not in taken_ids]
        if len(available_ids) != 0:  # if there are free drones, tell the user
            self.log.info(f"TCP connection made. Valid drone IDs: {uav_ids}. "
                          f"Of these the following are not yet taken: {available_ids}")
            available_ids_string = ",".join(available_ids)
            available_ids_bytes = available_ids_string.encode("utf-8")
            await drone_stream.send_all(available_ids_bytes)
            requested_id = await drone_stream.receive_some()
            requested_id = requested_id.decode("utf-8")
            try:
                uav: CrazyflieUAV = self.app.object_registry.find_by_id(requested_id)
                handler = DroneHandler(uav, drone_stream, self.log, self.configuration)
                self.drone_handlers.append(handler)
                self.log.info(f"Made handler for drone {requested_id}. "
                              f"Currently we have handlers for the following drones: "
                              f"{[handler.uav.id for handler in self.drone_handlers]}")
                await handler.define_hover()
                await drone_stream.send_all(b'success')
                await handler.listen()
                self.drone_handlers = [drone_handler for drone_handler in self.drone_handlers
                                       if drone_handler.uav.id != handler.uav.id]
                self.log.info(f"Removing handler for drone {handler.uav.id}. Remaining handlers:"
                              f"{[drone_handler.uav.id for drone_handler in self.drone_handlers]}")
            except KeyError:
                self.log.warning(f"UAV by ID {requested_id} is not found in the client registry.")
        else:  # if there aren't any drones left, tell them that
            self.log.warning(f"All drone IDs are accounted for.")
            await drone_stream.send_all(b'00')
```
This function is meant to create a DroneHandler object, which is responsible for all TCP communication with the client for a given drone. It has a client-side 'partner' function:
```python
async def establish_connection_with_handler(drone_id: str):
    drone_stream: trio.SocketStream = await trio.open_tcp_stream("127.0.0.1", PORT)
    available_ids_bytes: bytes = await drone_stream.receive_some()  # which drones does are free on the server's side?
    available_ids = available_ids_bytes.decode("utf-8").split(",")
    if drone_id in available_ids:  # if our drone is among the free drones, try to connect to it
        print(f"Available ids: {available_ids}, requesting id {drone_id}")
        await drone_stream.send_all(drone_id.encode("utf-8"))
        ack: bytes = await drone_stream.receive_some()
        if ack.decode("utf-8").lower() == "success":  # if the connection is accepted, the server replies "success"
            print(f"successfully created server-side handler for drone {drone_id}")
            return drone_stream
        else:
            return None
    else:
        print(f"Could not create drone handler for drone {drone_id}.")
        return None

```
When a TCP socket connection is made, the function checks the drones in its object registry, compares them to its list of handlers, and tells the client script which drone_ids are free. If the drone on behalf of which the client is requesting a handler is among the available drones, its ID is sent to the server. At this point a DroneHandler object is initialized with the drone's socket and CrazyflieUAV object, and appended to the list of handlers. 
On the client side, the `establish_connection_with_handler` returns the socket of the server-side handler if the connection is made successfully. Elsewise, None is returned, to signal failure: e.g. if the client tried to make a connection to a drone which isn't recognised by the server.
Having separate handlers with separate sockets for each drone means that we can't send a message to the wrong drone, and longer messages containing trajectories that take multiple TCP messages to transmit won't cause corrupted data, since they appear on different sockets and are saved to different variables. Each handler has a function running in an infinite loop called `listen()`. If anything goes wrong with the drone, this loop is exited and the handler for that particular drone is removed from the list of known handlers.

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
Each instance of `listen` will run in the nursery of the instance of `establish_drone_handler` that called it, meaning that while all sockets are being listened to at the same time, but for each socket, commands are carried out sequentially.  

Incoming commands are parsed to separate the argument from the command. The commands known by the server are stored in the `tcp_command_dict` along the information of whether they require an argument or not (for example, the command `takeoff` requires a height as its argument, but the command `land` doesn't). For now, 'payloads' are also supported along commands, although they aren't necessary.
The currently recognised commands are the following
- takeoff: takes off to a certain height if not airborne
- land: lands the drone if airborne
- hover: stops the current trajectory and initiates a hover if airborne by starting the 'fallback hover' trajectory, which was uploaded to the drone during the handler's initialization
- upload: writes a trajectory to the drone's trajectory memory
- starts: signals the drone to start traversing a previously uploaded trajectory

The takeoff, hover and land commands are fairly self-explanatory, so let's take a look at how the upload and start commands function!


