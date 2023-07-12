The extension's `run` method subscribes to the signal that gets raised when we receive a motion capture frame. 
We do this by entering the context manager `signals.use`. In this context, when we receive the signal, the function `partial(self._on_motion_capture_frame_received, handler=frame_handler)` gets called. 
```python
with ExitStack() as stack:
    # create a dedicated mocap frame handler
    frame_handler = AiMotionMocapFrameHandler(broadcast, port, channel)
    # subscribe to the motion capture frame signal
    stack.enter_context(
        signals.use(
            {
                "motion_capture:frame": partial(
                    self._on_motion_capture_frame_received,
                    handler=frame_handler,
                )
            }
        )
    )
    await trio.serve_tcp(self.TCP_Server, TCP_PORT)
```
We make sure to not exit the context by calling a function that doesn't ever return normally (like `await sleep_forever()` or the tcp server function). The function `partial(self._on_motion_capture_frame_received, handler=frame_handler)` is a so-called partial function, that calls `self._on_motion_capture_frame_received` with the keyword argument `handler` set to `frame_handler`, so that only the rest of the arguments need to be set. `self._on_motion_capture_frame_received`  looks like this by default:
```python
def _on_motion_capture_frame_received(
        self,
        sender,
        *,
        frame: "MotionCaptureFrame",
        handler: AiMotionMocapFrameHandler,
) -> None:
    handler.notify_frame(frame)
```
So when `handler` is not a required argument (since it's "hard-wired" to `frame_handler`), it now takes one positional argument (`sender`) and one keyword argument (`frame`). This is the required signature for the function passed to `signals.use()`: it has one mandatory positional argument, which is `sender`, and in addition, it may have additional keyword arguments, which are dependant on the signal. For the `motioncapture:frame` signal, we have a keyword argument `frame`, as can be determined from the motion_capture extension, where this signal is sent out:
```python
....
signal = app.import_api("signals").get("motion_capture:frame")
try:
    limiter = FrameRateLimiter(fps_limit)
    name_remapping = NameRemapping.from_configuration(
        configuration.get("mapping", {})
    )
    async with aclosing(limiter.iter_frames()) as gen:
        async for frame in gen:
            matched_items: List[MotionCaptureFrameItem] = []
            for item in frame.items:
                remapped_name = name_remapping(item.name)
                if remapped_name is not None:
                    item.name = remapped_name
                    matched_items.append(item)
             frame.items = matched_items
             signal.send(frame=frame)  # This line shows that we need a frame keyword argument
....
```
So this way the partial function satisfies the requirements for the function invoked for the signal, and the `handler.notify_frame(frame)` function gets called. Its code is found in the handler.py file. The frame handler is a `AiMotionMocapFrameHandler` type object, to which the broadcast function is passed. This broadcast function is imported from the crazyflie extension, because it requires a `connection` object, which is the purview of the crazyflie extension. This means that the crazyflie extension has to export an API that includes this function:
```python
class CrazyflieDronesExtension(UAVExtension[CrazyflieDriver]):
    """Extension that adds support for Crazyflie drones."""
....
    def broadcast(self, port, channel, packet) -> None:
        self._broadcaster(port, channel, packet)

    def exports(self):
        return {
            "broadcast" : self.broadcast,
        }
....
```
To sum it up, through the partial function, the extension's `_on_motion_capture_frame_received` function gets called, which merely invokes the handler's `notify frame` function.  
```python
def notify_frame(self, frame: "MotionCaptureFrame"):
    # Prefixes which we classify as non-UAV.
    valid_prefixes = ['bu', 'hook', 'test']
    poses: List[Tuple[int, Tuple[float, float, float], QuaternionXYZW]] = []
    for item in frame.items:
        for prefix in valid_prefixes:
            if item.name.startswith(prefix):
                try:
                    numeric_id = int(item.name[len(prefix):])
                except ValueError:
                    continue
                if item.attitude is not None and item.position is not None:
                    w, x, y, z = item.attitude
                    poses.append((numeric_id + self._cur_id, item.position, QuaternionXYZW(x, y, z, w)))
                    self._cur_id = 1 - self._cur_id
    # print("Starting to broadcast the poses: " + str(poses))
    for chunk in chunks(poses, 2):
        packet = bytes(
            [GenericLocalizationCommand.EXT_POSE_PACKED]
        ) + Localization.encode_external_pose_packed(chunk)
        # print(f"Broadcasting with time stamp: {time()}")
        self._broadcast(
            self._port,
            self._channel,
            packet,
        )
```
The `notify_frame` receives a `frame: "MotionCaptureFrame"` object, which stores all the items that the motion capture system recognised as a rigid body. The function checks the items' prefixes, to see if they need to be broadcast to the crazyflies. If the frame included items which are passive objects (identified by `valid_prefixes`), they are appended to a list, and this list is broadcast in chunks of 2 (because the crazyradio can only broadcast 2 pose-type objects at a time). The port and channel where the packets are broadcast is contained in the skybrushd.jsonc file. In addition to this, the handler has a `_cur_id` field, which is flipped between 0 and 1 between every broadcast. This gets added to the ID of the item (for the demonstration payload, the ID is 12), so that the same item gets broadcast with IDs of ID+1, then ID+0, then ID+1 again and so on. The reason for this can be found in the crazyflie drone's firmware. When a pose packet is received, a function saves the time between packets received: this time between poses is used to calculate the speed of passive objects, since they do not use an IMU. However, this function runs multiple times for one broadcast packet, which messes up the time calculation (several times in succession dt = 0). To avoid this, we check whether the ID of the packet matches the ID of the previous packet, and we only run the time calculation if the IDs differ. This way we only run dt calculation the first time we encounter a pose broadcast.