As mentioned in [the wiki's intro page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki#accessing-core-server-components-from-an-extension), your extension can import other extensions' API. This is exactly what we do with the "signals" extension: we import whatever functions it exports.
```python
signals = self.app.import_api("signals")
```
Looking at src/server/ext/signals.py, we see that there are two functions that this extension exports, one to create a signal, and one to subscribe to the signal:
```python
exports = {"get": get_signal, "use": use_signals}
```
The "motion_capture" extension uses `get()` to create a signal that gets emitted when a motion capture frame is received (in src/server/ext/motion_capture/extension.py):
```python
signal = app.import_api("signals").get("motion_capture:frame")
```
`signals.use` has to be passed a dictionary of signal names and functions, and returns a context manager with the signals. As we can see from the code below, in the aimotionlab extension, we subscribe to three signals: "motion_capture:frame", "show:upload" and "show:start". In order to make it possible for us to later have several nested context managers, we use an `ExitStack`, and enter the mentioned context manager like so:
```python
with ExitStack() as stack:
    # create a dedicated mocap frame handler
    frame_handler = AiMotionMocapFrameHandler(broadcast, port, channel)
    # subscribe to the motion capture frame signal
    async with trio.open_nursery() as nursery:
        stack.enter_context(
            signals.use(
                {
                    "motion_capture:frame": partial(
                        self._on_motion_capture_frame_received,
                        handler=frame_handler,
                        nursery=nursery
                    ),
                    "show:upload": self._on_show_upload,
                    "show:start": partial(
                        self._on_show_start,
                        nursery=nursery),
                }
            )
        )
        for port, func in self.port_features.items():
            nursery.start_soon(partial(trio.serve_tcp, handler=func, port=port, handler_nursery=nursery))
```
We have not mentioned the use for the last two lines of code; they are discussed in a [different wiki page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/TCP-Server). Their relevance is merely this: `trio.serve_tcp()` doesn't return. If it did, `nursery` and `stack` would close, and whatever context handlers were stored in `stack` would be lost. Simply put, we would unsubscribe from our signal. If we didn't have this function call at this spot, we would need to call another infinite function, such as `trio.sleep_forever()`.
When calling `signals.use()`, we provided a dictionary where the values were functions. These are the functions that get called when the signal is received. These functions must take a positional argument (sender), and whatever keyword arguments the signal specifies. In the case of "motion_capture:frame", this keyword argument is "frame" (as can be determined from src/server/ext/motion_capture/extension.py). The partial function `partial(self._on_motion_capture_frame_received, handler=frame_handler, nursery=nursery)` calls `_on_motion_capture_frame_received` with the arguments `handler` and `nursery` already set, so that its signature matches the requirements. This function adds an `AiMotionMocapFrameHandler` object's `notify_frame` method to the nursery. It's worth noting that simply calling the function seems simpler, however, the function invoked upon receiving a signal has to be synchronous, while `notify_frame` function is asynchronous. There are two ways to call an asynchronous function from a synchronous function:
-trio.run
-nursery.start_soon
However, trio.run cannot be called from an asynchronous context, which this is (since everything is taking place in the extension's asynchronous`run` method.



The extension's `run` method subscribes to the signal that gets raised when we receive a motion capture frame from the optitrack system.  
We do this by entering the context manager `signals.use`. In this context, when we receive the signal, the function `partial(self._on_motion_capture_frame_received, handler=frame_handler, nursery=nursery)` gets called. 
```python
with ExitStack() as stack:
    # create a dedicated mocap frame handler
    frame_handler = AiMotionMocapFrameHandler(broadcast, port, channel)
    # subscribe to the motion capture frame signal
    async with trio.open_nursery() as nursery:
        stack.enter_context(
            signals.use(
                {
                    "motion_capture:frame": partial(
                        self._on_motion_capture_frame_received,
                        handler=frame_handler,
                        nursery=nursery
                    )
                }
            )
        )
    )
    await trio.serve_tcp(self.establish_drone_handler, TCP_PORT, handler_nursery=nursery)
```
We make sure to not exit the context by calling a function that doesn't ever return normally (like `await sleep_forever()` or the tcp server function). The function `partial(self._on_motion_capture_frame_received, handler=frame_handler, nursery=nursery)` is a so-called partial function, that calls `self._on_motion_capture_frame_received` with the keyword argument `handler` set to `frame_handler` and the keyword argument 'nursery' set to the current nursery, so that only the rest of the arguments need to be set. `self._on_motion_capture_frame_received`  looks like this by default:
```python
def _on_motion_capture_frame_received(
        self,
        sender,
        *,
        frame: "MotionCaptureFrame",
        handler: AiMotionMocapFrameHandler,
        nursery: trio.Nursery
) -> None:
    crazyflies: List[Crazyflie] = self._crazyflies()
    nursery.start_soon(handler.notify_frame, frame, crazyflies)
```
So when `handler` and `nursery` are not required arguments (since they are hard-wired when called through the partial function), it now takes one positional argument (`sender`) and one keyword argument (`frame`). This is the required signature for the function passed to `signals.use()`: it has one mandatory positional argument, which is `sender`, and in addition, it may have additional keyword arguments, which are dependant on the signal. For the `motioncapture:frame` signal, we have a keyword argument `frame`, as can be determined from the motion_capture extension, where this signal is sent out:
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
So this way the partial function satisfies the requirements for the function invoked for the signal, and the `handler.notify_frame(frame)` function gets put into the nursery. Its code is found in the handler.py file. The frame handler is a `AiMotionMocapFrameHandler` type object, to which the broadcast function is passed. This broadcast function is imported from the crazyflie extension, because it requires a `connection` object, which is the purview of the crazyflie extension. This means that the crazyflie extension has to export an API that includes this function:
```python
class CrazyflieDronesExtension(UAVExtension[CrazyflieDriver]):
    """Extension that adds support for Crazyflie drones."""
....
    self._broadcasters: List[Callable] = []
    ....
    for index, spec in enumerate(connection_config):
        ....
        broadcaster = partial(nursery.start_soon, connection.broadcast)
        self._broadcasters.append(broadcaster)
    ....

    def broadcast(self, port, channel, packet) -> None:
        for broadcaster in self._broadcasters:
            broadcaster(port, channel, packet)
    def exports(self):
        return {
            "broadcast": self.broadcast,
        }
....
```
To sum it up, through the partial function, the extension's `_on_motion_capture_frame_received` function gets called, which merely invokes the handler's `notify frame` function.  
The `notify_frame` receives a `frame: "MotionCaptureFrame"` object, which stores all the items that the motion capture system recognised as a rigid body. The function checks the items' prefixes, to see if they need to be broadcast to the crazyflies. If the frame included items which are passive objects (identified by `valid_prefixes`), they are appended to a list, and this list is either broadcast in chunks of 2 (because the crazyradio can only broadcast 2 pose-type objects at a time), or sent directly to the drone if we want to avoid compressing the RPY information. The port and channel where the packets are broadcast is contained in the skybrushd.jsonc file. In addition to this, if we are broadcasting packed quaternions, the handler has a `_cur_id` field, which is flipped between 0 and 1 between every broadcast. This gets added to the ID of the item (for the demonstration payload, the ID is 12), so that the same item gets broadcast with IDs of ID+1, then ID+0, then ID+1 again and so on. The reason for this can be found in the crazyflie drone's firmware. When a pose packet is received, a function saves the time between packets received: this time between poses is used to calculate the speed of passive objects, since they do not use an IMU. However, this function runs multiple times for one broadcast packet, which messes up the time calculation (several times in succession dt = 0). To avoid this, we check whether the ID of the packet matches the ID of the previous packet, and we only run the time calculation if the IDs differ. This way we only run dt calculation the first time we encounter a pose broadcast.