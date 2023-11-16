As mentioned in [the wiki's intro page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki#accessing-core-server-components-from-an-extension), your extension can import other extensions' API. This is exactly what we do with the "signals" extension: we import whatever functions it exports.
```python
signals = self.app.import_api("signals")
```
Looking at src/server/ext/signals.py, we see that there are two functions that this extension exports, one to create a signal (which we can then trigger if we need to), and one to subscribe to a signal:
```python
exports = {"get": get_signal, "use": use_signals}
```
The "motion_capture" extension uses `get()` to create a signal that gets emitted when a motion capture frame is received (in src/server/ext/motion_capture/extension.py):
```python
signal = app.import_api("signals").get("motion_capture:frame")
```
`signals.use()` has to be passed a dictionary of signal names and functions, and returns a context manager with the signals. As we can see from the code below, in the aimotionlab extension, we subscribe to three signals: `"motion_capture:frame"`, `"show:upload"` and `"show:start"`. In order to make it possible for us to later have several nested context managers, we use an [`ExitStack`](https://docs.python.org/3/library/contextlib.html#contextlib.ExitStack), and enter the mentioned context manager like so:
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
Unfortunately, since `trio.open_nursery()` is an async context manager, we can't add it to the stack with `stack.enter_context`, we would need an [`AsyncExitStack`](https://docs.python.org/3/library/contextlib.html#contextlib.AsyncExitStack).
We have not mentioned the use for the last two lines of code; they are discussed in a [different wiki page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/TCP-Server). Their relevance is merely this: `trio.serve_tcp()` doesn't return. If it did, `nursery` and `stack` would close, and whatever context handlers were stored in `stack` would be lost. Simply put, we would unsubscribe from our signal. If we didn't have this function call at this spot, we would need to call another infinite function, such as `trio.sleep_forever()`.
When calling `signals.use()`, we provided a dictionary where the values were functions. These are the functions that get called when each signal is received. These functions must take a positional argument (sender), and whatever keyword arguments the signal specifies. In the case of `"motion_capture:frame"`, this keyword argument is `frame` (as can be determined from src/server/ext/motion_capture/extension.py). The partial function `partial(self._on_motion_capture_frame_received, handler=frame_handler, nursery=nursery)` calls `_on_motion_capture_frame_received` with the arguments `handler` and `nursery` already set, so that its signature matches the requirements. This function adds an `AiMotionMocapFrameHandler` object's `notify_frame` method to the nursery:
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
It's worth noting that simply calling the function seems simpler, than adding it to a nursery, however, the function invoked upon receiving a signal has to be synchronous, while the `notify_frame` function is asynchronous. There are two ways to call an asynchronous function from a synchronous function:
- trio.run
- nursery.start_soon

However, trio.run cannot be called from an asynchronous context, which this is (since everything is taking place in the extension's asynchronous`run` method).

The frame handler is a `AiMotionMocapFrameHandler` type object, its implementation is found in src/flockwave/server/ext/aimotionlab/frame_handler.py. It gets initialized with the broadcast function, which is imported from the crazyflie extension:
```python
broadcast = self.app.import_api("crazyflie").broadcast
```
This is the function that we can use to broadcast a packet to all crazyflies connected to the server. This feature is the purview of the "crazyflie" extension, so it's good practice to import the method instead of implementing our own. However, this means that the crazyflie extension has to export an API that includes this function (in src/flockwave/server/ext/crazyflie/extension.py):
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
So when we call the imported the `broadcast()` function, it calls the "crazyflie" extension's `broadcaster()` function for every connected crazyradio.
To sum it up, through the partial function, the extension's `_on_motion_capture_frame_received()` function gets called, which merely invokes the handler's `notify frame()` function. The `notify_frame()` receives a `frame: "MotionCaptureFrame"` object, which stores all the items that the motion capture system recognised as a rigid body. The function checks the items' prefixes, to see if they need to be broadcast to the crazyflies. If the frame included items which are passive objects (identified by `valid_prefixes`), they are appended to a list. This list is either broadcast in chunks of 2 (because the crazyradio can only broadcast 2 pose-type objects at a time), or sent directly to each drone. When broadcasting, we 'pack' the quaternions into a uint32, where 8 bits are left for each coordinate of the quaternion. This means smaller bandwidth usage, but worse accuracy. In cases where accuracy is key, we will not pack the quaternions, and instead send the packets directly.
The port and channel where the packets are broadcast is contained in the skybrushd.jsonc file. We use port 1, since [it is unused in the regular crazyflie firmware](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/crtp/).

It is worth noting that when we are broadcasting packed quaternions, we have the option to broadcast an ID. Normally, the ID is the ID of the UAV, and each drone can decide based on the ID, whether the packet received contains its own information, or not. When we send packets directly, this is not needed, since each drone only receives its own pose. When we are broadcasting a different, passive non-uav object's data to the drones, we could use this ID to select the items we want to use for the drone's control. However, currently we only use one passive object at AiMotionlab, and therefore this ID field could be left unused.
Therefore, we found another use for it: the handler has a `_cur_id` field, which is flipped between 0 and 1 between every broadcast. This gets added to the ID of the item (for the demonstration payload, the ID is 12), so that the same item gets broadcast with IDs of ID+1, then ID+0, then ID+1 again and so on. The reason for this can be found in the crazyflie drone's firmware. When a pose packet is received, a callback function saves the time between packets received: this time between poses is used to calculate the speed of passive objects, since they do not use an IMU. However, this function runs multiple times for one broadcast packet, which messes up the time calculation (several times in succession dt = 0). To avoid this, in the drone firmware we check whether the ID of the packet matches the ID of the previous packet, and we only run the time calculation if the IDs differ. This means that the callback will get called several times for ID+0, but the calculations will only run once, and we will get the time until the last packet was received. Then the calculations will only happen again if we receive ID+1, and so on.