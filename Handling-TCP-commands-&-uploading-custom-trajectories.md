The TCP connection
------------
The extension's `run` function listen for incoming TCP connections, and for each connected [client](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/A-TCP-Client:-Palko-Demo) start a task running the function `self.TCP_Server(self, server_stream)`:
```python
await trio.serve_tcp(self.TCP_Server, TCP_PORT)
```
This function runs in an infinite loop, trying to read incoming data.
```python
async def TCP_Server(self, server_stream: trio.SocketStream):
    ....
    while True:
        if not self._transmission_active:
            try:
                self._stream_data: bytes = await server_stream.receive_some()
                if not self._stream_data:
                    break
                ID, cmd, arg = self.parse(self._stream_data, self._tcp_command_dict)
                # Allow trajectory transmission. This is then blocked after a trajectory is handled to avoid
                # unnecessarily uploading a trajectory several times when we transmit the trajectory to several
                # drones at once.
                self._block_transmission = False
                if int(ID) == 0:
                    await self.cmd_to_all_drones(cmd, server_stream, arg)
                else:
                    await self.cmd_to_single_drone(cmd, ID, server_stream, arg)
            except Exception as exc:
                self.log.warning(f"TCP server crashed: {exc!r}")
```
The data might include a trajectory file, which can take several consecutive calls of `receive_some()` to read, which means that not every `receive_some()` will be a full command message. To indicate this, we set `self._transmission_active` when a trajectory starts being transmitted, and unset it when the transmission is complete. When we get a message from the [client](https://github.com/AIMotionLab-SZTAKI/skybrush-ext-aimotionlab/wiki/The-TCP-client), but it's in the middle of the transmission, we don't try to parse a message as if it were a normal command. Speaking of _normal commands_ and _parsing_, the extension expects incoming commands to match a certain footprint, which looks like this:`b'CMDSTART_ID_command_argument(optional)_payload(optional)_EOF'`. Recognised commands are stored in a dictionary along with the following information: 
 - does the command take an argument (like the takeoff height for a takeoff command)
 - what kind of argument the command takes (is it a float? is it a string?)
 - does the command take a payload (like a trajectory file)
 - what function should be called to handle the command
```python
# The dictionary keeping track of valid commands. Should match up for the client and the server, but we validate
# whether an incoming command is recognized anyway. Layout is like this:
# command: (handler_function, (does_it_take_argument, argument_type), does_it_take_payload)
_tcp_command_dict: Dict[bytes, Tuple[Callable[[Extension, CrazyflieUAV, trio.SocketStream, bytes], None], Tuple[bool, Any], bool]] = {
    b"takeoff": (takeoff, (True, float), False),  # The command takeoff takes a float argument and expects no payload
    b"land": (land, (False, None), False),  # The command land takes no argument and expects no payload
    b"traj": (traj, (True, str), True),  # The command traj takes a str argument and expects a payload
    b"hover": (hover, (False, None), False),
}
```
These commands are parsed by the `parse` function, which returns a tuple containing the ID of the drone to which the command was addressed (0 for all available drones), the command, and the argument.
If a command is addressed to a single drone, the extension checks the registry if a drone with that ID can be found. If the answer is yes, a `CrazyflieUAV` object is created to handle the communication with the drone, and the appropriate function (as determined by the command dictionary) is called. As of writing this Wiki page, the recognised commands are _takeoff_, _land_, _hover_, and _traj_.

The takeoff and land commands
----------------------
 These commands are fairly straightforward: They check the uav's state to determine whether the command can be safely completed, and call the CrazyflieUAV object's appropriate function, which in turn controls the high level commander of the drone. They also print feedback messages to the server and the [client](https://github.com/AIMotionLab-SZTAKI/skybrush-ext-aimotionlab/wiki/The-TCP-client) to let the user know how the command he sent is doing.
```python
async def takeoff(self, uav: CrazyflieUAV, server_stream: trio.SocketStream, arg):
    try:
        arg = float(arg)
        if arg < 0.1 or arg > 1.5:
            arg = 0.5
            self.log.warning("Takeoff height was out of allowed bounds, taking off to 0.5m")
        if uav._airborne:
            self.log.warning(f"Drone {uav.id} is already airborne, takeoff command wasn't dispatched.")
            await server_stream.send_all(b"Drone is already airborne, takeoff command wasn't dispatched.")
        else:
            await uav.takeoff(altitude=arg)
            await server_stream.send_all(b'Takeoff command dispatched to drone.')
            self.log.info(f"Takeoff command dispatched to drone {uav.id}.")
    except ValueError:
        self.log.warning("Takeoff argument is not a float.")

 async def land(self, uav: CrazyflieUAV, server_stream: trio.SocketStream, arg):
    if uav._airborne:
        await uav.land()
        await server_stream.send_all(b'Land command dispatched to drone.')
        self.log.info(f"Land command dispatched to drone {uav.id}.")
    else:
        self.log.warning(f"Drone {uav.id} is already on the ground, land command wasn't dispatched.")
        await server_stream.send_all(b"Drone is already on the ground, land command wasn't dispatched.")
```

The Trajectory command
----------------------
The trajectory command carries with it a payload, which is the trajectory file (json format). When this command is received, we need to:
1. pause the parsing of commands until the whole trajectory file arrives to the TCP server
2. initiate a hover, so that by the time the trajectory is processed, the drone doesn't shift away from the intended starting point of the trajectory
3. upload the trajectory to the drone's memory
4. start the new trajectory

```python
async def traj(self, uav: CrazyflieUAV, server_stream: trio.SocketStream, arg: bytes):
    await self.handle_transmission(server_stream)
    await self.handle_new_traj(uav, server_stream, arg)
```
The `handle_transmission` function checks the stream data, and looks for the first `b'{'` character, which identifies the beginning of a json file. It saves whatever is after the `b'{'`, sets `self._transmission_active` and appends incoming messages from the [client](https://github.com/AIMotionLab-SZTAKI/skybrush-ext-aimotionlab/wiki/The-TCP-client) until one of them ends with the required `b'EOF'`, meaning that the transmission is over and `self._transmission_active` can be cleared, allowing commands to be processed again. 

```python
async def handle_transmission(self, server_stream: trio.SocketStream):
    if not self._block_transmission:
        await server_stream.send_all(b'Transmission of trajectory started.')
        self.log.info("Transmission of trajectory started.")
        # Find where the json file begins
        start_index = self._stream_data.find(b'{')
        # If the command was 'traj', then a json file must follow. If it doesn't (we can't find the beginning b'{'),
        # then the command or the file was corrupted.
        if start_index == -1:
            self.log.warning("Corrupted trajectory file.")
            return
        else:
            self._traj = self._stream_data[start_index:]
        self._transmission_active = True  # signal we're in the middle of transmission
        while not self._traj.endswith(b'_EOF'):  # receive data until we see that the file has ended
            self._traj += await server_stream.receive_some()  # append the new data to the already received data
        self._traj = self._traj[:-len(b'_EOF')]  # once finished, remove the EOF indicator
        self._transmission_active = False  # then signal that the transmission has ended
        self.log.info("Transmission of trajectory finished.")
        await server_stream.send_all(b'Transmission of trajectory finished.')
```
This process is complicated a bit by the use case where we want to upload the same trajectory to several drones at once. In this case, the body of `self.handle_transmission` should only run once, whereas `self.traj` will be called for every drone. For this purpose, the function `self.handle_new_traj` (which runs _after_ `self.handle_transmission`) sets the variable `self._block_transmission`, and this is only cleared when a new command arrives from the [client](https://github.com/AIMotionLab-SZTAKI/skybrush-ext-aimotionlab/wiki/The-TCP-client). This way the transmission is handled only once, and then the trajectory is uploaded to every drone. Likely this could be handled more gracefully, however, that would require restructuring how trajectories are handled (TODO).

Before discussing how the trajectory is uploaded to the drone, we need to discuss how we handle the memory partitions in the drone's trajectory memory. The drone currently has 4096 bytes' worth of trajectory memory, where trajectories can be defined. To each trajectory belongs an ID, which can be used to tell the drone which trajectory to run. When designing the extension we had the following ideas about how trajectories should be handled:
- The show framework of the skybrush server should be utilized for the ease of use it provides in the Skybrush Live, as well as its convenient gui. The show framework doesn't actually ask which trajectory the drone is traversing, meaning that it will handle the drone's error messages/emergency landings/low battery state/etc; without a care of which trajectory we are using 'under the hood'.
- In the trajectory memory, two partitions are maintained for two separate trajectories. One is going to be the active trajectory we are traversing at a given moment in time, the other is the partition where we are uploading the new upcoming trajectory.
- In addition, two lightweight partitions shall be maintained:
   - One for the storing of the 'dummy' trajectory that we initially start the skybrush show with
   - A fallback hover trajectory that we return to while trajectory uploading is handled (as mentioned above)
- The size and address of these partitions is kept in skybrushd.jsonc. If the trajectory memory of the crazyflie is increased, the partitions ought to be modified to be up to date. The two larger partitions where the actual custom trajectories are going to be uploaded have IDs 2 and 3, so we can swap between them like so: `Active_traj_ID = 5 - Active_traj_ID`

To properly maintain these partitions, we only write to the drone's memory using the `write_safely` function, which returns a tuple signaling whether the writing was successful (did the trajectory fit into the intended partition), and where the trajectory begins in the memory:
```python
async def write_safely(self, traj_id: int, handler, data) -> Tuple[bool, Union[int, None]]:
    # Function to upload trajectories to the drone while keeping each trajectory confined to its allotted partition.
    # Check the configuration: For a particular trajectory ID, what is the starting address of the allowed
    # partition, and what's its size? Return with info about whether the trajectory fits into the partition, and the
    # start address. This start address will be slightly different from the beginning of the partition, because the
    # data written to the partition will begin with the checksum, and only then does the trajectory data begin.
    start_addr = self._memory_partitions[traj_id]["start"]
    allowed_size = self._memory_partitions[traj_id]["size"]
    checksum_length = len(crc32(data))
    self.log.info(f"Checksum length: {checksum_length}, data length: {len(data)}, allowed size: {allowed_size}")
    if len(data)+checksum_length <= allowed_size:
        checksum_length = await write_with_checksum(handler, start_addr, data, only_if_changed=True)
        # self.log.info(f"Wrote trajectory to address {start_addr}")
        return True, start_addr+checksum_length
    else:
        return False, None
```
The function achieves this by looking at the config file, checking the memory allocated to it, then comparing it with the size of the data to be written and checksum. A checksum (crc32) is used in order to make sure that we're not uploading a duplicate of the trajectory. The function 'write_with_checksum' will not overwrite the existing data if the checksum of the new data is the same. This checksum is written before the data of the trajectory, meaning that the starting address of the trajectory will be shifted by the length of the checksum.

Now we know everything needed to understand how the handling of trajectories works:
```python
async def handle_new_traj(self, uav: CrazyflieUAV, server_stream: trio.SocketStream, arg: bytes):
....
    is_valid, is_relative = self.get_traj_type(arg)
    if uav.is_running_show and uav._airborne and is_valid:
        cf = uav._get_crazyflie()  # access to protected member
        # If this is the first trajectory uploaded, we've not yet defined a hover trajectory: do so.
        if not self._hover_traj_defined[uav.id]:
            await self.upload_hover(uav)
        # initiate hover while we switch trajectories so that we don't drift too far
        await cf.high_level_commander.start_trajectory(1, time_scale=1, relative=True, reversed=False)
        try:
            trajectory_memory = await cf.mem.find(MemoryType.TRAJECTORY)
        except ValueError:
            raise RuntimeError("Trajectories are not supported on this drone") from None
        trajectory_data = json.loads(self._traj.decode('utf-8'))
        trajectory = TrajectorySpecification(trajectory_data)
        data = encode_trajectory(trajectory, encoding=TrajectoryEncoding.COMPRESSED)
        # The trajectory IDs we upload to are 2 and 3, we swap between them like so:
        upcoming_traj_ID = 5 - self._active_traj_ID
        # Try to write the data (at this point we don't know whether it's too long or not, write_safely will tell)
        write_success, addr = await self.write_safely(upcoming_traj_ID, trajectory_memory, data)
        if write_success:
            await cf.high_level_commander.define_trajectory(
                upcoming_traj_ID, addr=addr, type=TrajectoryType.COMPRESSED)
            self.log.info(
                f"Defined trajectory on ID {upcoming_traj_ID} for drone {uav.id}(currently active ID is {self._active_traj_ID}).")
            await cf.high_level_commander.start_trajectory(upcoming_traj_ID, time_scale=1, relative=is_relative,reversed=False)
            self.log.info(f"Started trajectory on ID {upcoming_traj_ID} for drone {uav.id}")
            # We are now playing the trajectory with the new ID: adjust the active ID accordingly.
            self._active_traj_ID = upcoming_traj_ID
        else:
            self.log.warning(f"Trajectory is too long.")
    else:
        self.log.warning(f"Drone {uav.id} is not airborne, running a show. Start the hover show to upload trajectories.")
        await server_stream.send_all(b"Drone is not airborne, running a show. Start the hover show to upload trajectories.")
    self._block_transmission = True
```
For a trajectory command, the argument is supposed to tell the extension whether the trajectory should be interpreted as relative or absolute. If we determined that the argument fits into one of these categories, and the drone is mid-air in a show, we are allowed to proceed. 

In case we have not defined the fallback trajectory yet (ID of 1), then we should define it here, and switch over to it while we handle longer operations regarding the new trajectory. In the future, if we are convinced that these operations (as well as the calculations that need to be run on the path-planner PC) are fast enough to not be an issue, we may decide to skip this hover. After this, the process is as follows:
1. create a memory handler that can be used to read from and write to the trajectory memory
2. from the raw binary representation which we used to transmit the trajectory, decode it and organize it into a dictionary/json object.
3. this object can now be converted into a TrajectorySpecification object that can be encoded into a format that the drone can read
4. if we can safely _write_ this data to the memory partition that the upcoming trajectory ID tells us, we are ready to _define_ the trajectory (writing it and defining it are two separate things as can be seen from the code)
5. with all this done, the trajectory may be started, and the server & [client](https://github.com/AIMotionLab-SZTAKI/skybrush-ext-aimotionlab/wiki/The-TCP-client) notified about this fact