During the development of the "aimotionlab" extension, several changes were made to the Skybrush server _other than the introduction of the extension_. This page discusses these changes. To this end, changes that are an obvious consequence of the extension's introduction (such as the extra settings relating to the extension is skybrushd.jsonc) will not be discussed.
## "Crazyflie" extension: exporting the broadcaster
As discussed in a [different wiki page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/Broadcasting-passive-objects'-pose-to-the-crazyflie-drones), in order for other extensions to be able to broadcast to the crazyflie drones, the crazyflie extension has to export the function it uses for this purpose. Since this was already discussed, we will not go into detail.
## Skyc files
Several changes were made to extend the functionality of Skyc files. Before looking at them, let's discuss what Skyc files are.

Skyc files (extension .skyc) are .zip files, which contain the specification of a drone show. They contain metadata about the show in general in show.json, notable timestamps in cues.json, and a folder called drones. In drones, there is a subfolder for each drone, the number of which must match the number of drones prescribed in show.json. In these subfolders, there are two .json files each: the trajectory (trajectory.json) and [light program](https://www.bitcraze.io/products/led-ring-deck/) (lights.json). Lights.json may be omitted if no light show is planned, although show.json ought to be modified accordingly.
### trajectory.json
The file contains a dictionary with the following keys:
* "version": currently only trajectories of version 1 are supported
* "points" the Bezier control points of the curve, which we will discuss before long
* "takeoffTime": the start time of the trajectory
* "landingTime": the end time of the trajectory
* "type": the representation type of the trajectory (new addition)

The value for "points" is a list of [Bézier control points](https://pomax.github.io/bezierinfo/). A curve given in Bézier control points will start at the first control point, end at the last control point, and fit into the polygon given by the control points, being tangential to its sides at its start and end. Since the curve is a series of such segments fitted together, the last point of a segment is the same as the first point of the next segment, and therefore storing them both is not necessary. "points" looks like this:
<br>
[<br>
&nbsp;&nbsp;9.175,<br>
&nbsp;&nbsp;[-0.79, 0.74, 1.03],<br>
&nbsp;&nbsp;[ [-0.76, 1.13, 1.06] ]<br>
],<br>
[<br>
&nbsp;&nbsp;10.125,<br>
&nbsp;&nbsp;[-0.8, -0.02, 0.98],<br>
&nbsp;&nbsp;[ [-0.8, 0.53, 1.02], [-0.81, 0.21, 1.0] ]<br>
],<br>

Above you can see two segments. A segment consists of:
* A timestamp: this is _when_ the segment should end
* A point: this is _where_ the segment should end
* A list of points, of variable length. The length may be 0, an empty list, meaning a straight line from the end of the last segment to the end of the current segment. If there are points here, they are the 'middle' control points of the Bézier curve, meaning points that are not the first or last control points.

A way to think of it is: "go to this point, and arrive at this time, using these control points". If we wanted to get the formal Bézier curve of this segment, its control points would be: [the last curve's endpoint, the 'middle' control points, the endpoint]. 
### show.json
This file is also a dictionary, which contains metadata about the show: whether a light show is expected, how many drones there are, and where each file is found in the subfolders. The json dictionary has a key called "swarm", which in turn is a dictionary with a key called "drones", which is a list, containing a dictionary for each drone. This latest dictionary's items are important to set, since they may be used for preflight checks during a show. For example: "home" will be used to determine which actual drone will correspond to a given trajectory if there are several drones, and will also prevent launching the show if no drones match this home position.

## Adding POLY4D trajectory representation
Although this feature was already somewhat present, it was not fully supported in the Skybrush server. As mentioned [in a different wiki page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/TCP-Server), the crazyflie drones have two trajectory representations: ["compressed", and "raw"](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/trajectory_formats/). The Skybrush server almost exclusively relied on the compressed format, based on Bézier curves. This is the reason Skyc files use Bézier curves in their trajectory.json files. As mentioned, the control points (coefficients) of Bézier curves have a much more tangible effect on the resulting curve than polynomial coefficients, since they each represent a 3D point in space. This means that however accurately we represent these points will be the accuracy of the resulting curve. In this case, this is millimeter accuracy for coordinates, and in terms of time, millisecond accuracy. This accuracy is fine in some cases, but may cause issues in controls that are very reliant on the continuity of the curve and its derivatives at the points where trajectory segments connect. To this end, we needed to use the raw representation in order to increase accuracy, at the cost of trajectories taking more space in the memory. 
<br>In the stock Skybrush version, the process of trajectory upload was the following:
```python
#in function upload_show():
trajectory = get_trajectory_from_show_specification(show) #TrajectorySpecification
...
await self._upload_trajectory_and_fence(trajectory, home, fence_config=self.driver.fence_config)
```
This results in a TrajectorySpecification object, which reads the data in trajectory.json into its `_data`, and provides extra information about it through properties (such as a bounding box). This object can be passed to `_upload_trajectory_and_fence()`, which sets several trajectory-related parameters for the drone, such as home_position and landing height, but its most important task is encoding the trajectory into a format which can be written in the drone's trajectory memory. Before implementing POLY4D trajectories, this process was as simple as this:
```python
data = encode_trajectory(trajectory, encoding=TrajectoryEncoding.COMPRESSED)
addr = await write_with_checksum(trajectory_memory, 0, data, only_if_changed=True)
await cf.high_level_commander.define_trajectory(0, addr=addr, type=TrajectoryType.COMPRESSED)
```
In order to differentiate between POLY4D (raw) and COMPRESSED trajectories, we added the key "type" to trajectory.json, which is what decides how the encoding happens in `encode_trajectory`. When it comes to trajectory.json, it would've been possible to store the polynomial coefficients instead of the Bézier curves if we're going to convert to POLY4D anyway, however, we wanted to make use of the other properties and features that a `TrajectorySpecification` offers, which require Bézier control points. This means that even if we want the trajectory to be stored raw in the drone's memory (which we indicate by setting "tpye" to "POLY4D"), we must send it as a series of Bezier curves. Therefore, in our fork of the Skybrush server, the data encoding looks like this:
```python
traj_type = trajectory._data.get("type", "COMPRESSED")
if traj_type == "POLY4D":
    data = encode_trajectory(trajectory, encoding=TrajectoryEncoding.POLY4D)
    addr = await write_with_checksum(
        trajectory_memory, 0, data, only_if_changed=True
    )
    await cf.high_level_commander.define_trajectory(
        0, addr=addr, num_pieces=len(trajectory._data.get("points")), type=TrajectoryType.POLY4D
    )
else:
    data = encode_trajectory(trajectory, encoding=TrajectoryEncoding.COMPRESSED)
    addr = await write_with_checksum(
        trajectory_memory, 0, data, only_if_changed=True
    )
    await cf.high_level_commander.define_trajectory(
        0, addr=addr, type=TrajectoryType.COMPRESSED
    )
...
def encode_trajectory(
    trajectory: TrajectorySpecification,
    *,
    encoding: TrajectoryEncoding = TrajectoryEncoding.POLY4D,
) -> bytes:
    if encoding is TrajectoryEncoding.POLY4D:
        polynomials = to_poly4d_sequence(trajectory)
        result = b"".join(polynomial.encode() for polynomial in polynomials)
    else:
        encoder = SegmentEncoder(scale=1)
        encoded = encoder.iter_encode_multiple_segments(
            trajectory.iter_segments(max_length=65)
        )
        result = b"".join(encoded) + b"\x00\x00\x00"
    return result
```
Evidently, the default value of `traj_type` is set to "COMPRESSED", which leads to the code path used by the stock Skybrush server. This ensures backwards compatibility with older Skyc files. The actual maths of converting Bézier curves into polynomial coefficients happens in `to_poly4d_sequence`, which merely raised an error in the stock Skybrush server before we implemented it. Note, that the compressed representation can only work with [Bézier curves of degree 0, 1, 3 and 7](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/trajectory_formats/). Therefore, the number of inside control points may only be 0, 2 or 6. However, when using POLY4D representation, any number of control points may be given between 0 and 6, and they will be converted to a polynomial of equal degree. Once the trajectory has been uploaded to the drone, and defined with an ID, starting it and traversing it can be handled the same way regardless of type, as this is now the purview of the crazyflie firmware.
<br>Note, that when controlling the drones via the "aimotionlab" extension's [TCP Server](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/TCP-Server), POLY4D representation has not been implemented. In other words, as of the writing of this wiki, this is a .skyc file only feature.
## Yaw trajectories
As the purpose of the Skybrush server was to handle a large amount of drones for large shows, especially light shows, it wasn't a requirement to make it possible to give heading to the drones. This is another way we have extended the functionality of the Skybrush server: should a trajectory specification have coordinates that are 4-dimensional instead of 3, the server automatically assumes that the fourth coordinate is referring to the heading, in degrees. <br>
The Bézier curves describing the trajectories have so far been of type `TrajectorySegment`, which has a field called `points` of type `List[Point]`. In order to not cause incompatibility with operations using a `TrajectorySegment`'s `points`, instead of broadening the definition of `Point` to 4D from 3D, we handle the headings separately:
```python
@dataclass(frozen=True)
class TrajectorySegment:
    """A single segment in a trajectory specification."""

    t: float
    """The start time of the segment, relative to the takeoff time of the
    trajectory.
    """

    duration: float
    """The total duration of the segment."""

    points: List[Point]
    """The control points of the segment, including the start and end point."""

    yaws: Optional[List[float]] = None
    """New addition. Instead of adding the yaws to the points, we treat them separately, so that operations that 
    involve the points don't need to be reworked to consider 4 dimensions. Instead, we just add new operations to 
    handle the yaw trajectory where needed."""
...
```
`yaws` gets initialized as None, therefore which we can use as a check to see if there are headings given, whenever we need to process a trajectory (such as in `encoder.iter_encode_multiple_segments` and  in `to_poly4d_sequence` in `encode_trajectory`). Note, that headings should be given as degrees in trajectory.json files. When it comes to a skyc file, as mentioned earlier, during the 'preflight check' phase of a show upload, the home position for each drone is verified, to avoid crashes. Similarly, the orientation of the drone is also checked: we may provide an additional dictionary item in an element of swarm["drones"], called "startYaw". The orientation of the drone has to be within 15 degrees of this heading for the preflight check to pass. If no "startYaw" is provided, it is presumed to be 0 degrees.
## Controller switches
When it comes to trajectories with distinct phases (like the AiMotionlab transportation demo), different controllers may be desirable for each part of the trajectory. This information is stored in show.json for each drone, in a dictionary item: 
<br>`"controllers": [[22.004,6], [26.004,8]]`. For each item in the list, when the drone show reaches that timestamp, the given controller is set for the given drone. To this end, a signal is generated during a show upload (when the skybrush server uploads the contents of trajectory.json files to the drones), and at the show's start: 
```python
async def handle_command___show_upload(self, uav: "CrazyflieUAV", *, show):
    """Handles a drone show upload request for the given UAV.
    Parameters:
        show: the show data
    """
    await uav.upload_show(show, remember=True)
    if self.preferred_controller is not None:
        await uav.set_parameter(
            "stabilizer.controller", int(self.preferred_controller)
        )
    controllers = show.get("controllers", None)
    assert self.app is not None
    controllers = (uav.id, controllers)
    upload_signal = self.app.import_api("signals").get("show:upload")
    upload_signal.send(self, controllers=controllers)
...
async def _start_show_when_needed(self) -> None:
    assert self.app is not None
    start_signal = self.app.import_api("signals").get("show:start")

    assert self._clock is not None
    await wait_until(self._clock, seconds=0, edge_triggered=True)

    self._start_uavs_if_needed()
    start_signal.send(self)
    ...

```
Signals are a part of the ["signals" extension](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/Broadcasting-passive-objects'-pose-to-the-crazyflie-drones), used for communication between extensions. The first signal is called "show:upload", which calls the function subscribed to it with the parameter `controllers` extracted from show.json.The second signal is called "show:start", which doesn't pass any extra arguments to subscribed function. In the "aimotionlab" extension, we subscribe to these signals with the following functions:
```python
def _on_show_upload(self, sender, controllers):
    if controllers[1] is None:
        if controllers[0] in self.controller_switches:
            del self.controller_switches[controllers[0]]
            self.log.warning(f"Previously saved controller switch deleted for drone {controllers[0]}")
        else:
            pass
    else:
        self.log.warning(f"Controller switches detected for drone {controllers[0]}")
        self.controller_switches[controllers[0]] = controllers[1]
...
def _on_show_start(self, sender, *, nursery):
    if len(self.controller_switches) > 0:
        start_time = trio.current_time()
        # save this so we can clear self.controller_switches and avoid 'leftover' switches from previous uploads.
        # In other words, if we want to include controller switches, we must do a fresh upload before a show start
        controller_switches = deepcopy(self.controller_switches)
        self.controller_switches = {}
        self.log.warning(f"Controller switches cleared!")
        for uav_id in controller_switches.keys():
            uav: CrazyflieUAV = self.app.object_registry.find_by_id(uav_id)
            controller_switches = [[start_time + controller_switch[0], controller_switch[1]] for controller_switch in
                                   controller_switches[uav_id]]
            nursery.start_soon(self._perform_controller_switches, uav, controller_switches)
```
The first function saves the information of `controllers` in the extension's instance, to be used when starting the show. The second function clears the controller switches from the extension, and starts a process that dispatches the controller switches:
```python
async def _perform_controller_switches(self, uav: CrazyflieUAV, switches):
    if uav.is_in_drone_show_mode:
        for switch in switches:
            switch_time = switch[0]
            switch_controller = switch[1]
            await sleep_until(switch_time)
            if uav.is_running_show and uav._airborne:
                await uav.set_parameter("stabilizer.controller", switch_controller)
    else:
        return
```
A few things to note about these functions:
* The controller switches are only available for skyc shows, as they must be specified in show.json. They may, after all, be independent from the trajectory itself: the same trajectory can be traversed with any number of controller configurations.
* Controller switches are uploaded whenever the trajectory is uploaded to the drone. They are cleared when the trajectory is started. This is to avoid starting a trajectory with controller switches not designed for it. If the show start didn't clear the controller, and we uploaded a show without trajectories (that doesn't overwrite the controller switches), the controllers could be switched unexpectedly. 
* A 'controller switch' is just a setting of a parameter among the [crazyflie parameters](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/userguides/logparam/). In the long term, it is planned to generalize this into a framework where we could provide a clean way of setting timestamps for any parameter to be changed (for example, start logging a certain number of seconds after takeoff, then stop logging after landing).

