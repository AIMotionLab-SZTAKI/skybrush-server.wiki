One of our main goals in designing the "aimotionlab" extension was to provide our own custom interface to the drones, in order to send commands from scripts without resorting to the use of Skybrush Live. For this reason the extension handles several TCP ports which can be used to communicate with the Skybrush server.
# Port features
The "aimotionlab" extension has a dictionary `port_features` which maps the port numbers to a callable. The following piece of code listens for connections on the ports, and for each client, launches an instance of the corresponding callable (in the same nursery):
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

