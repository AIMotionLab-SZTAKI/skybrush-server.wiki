During the development of the "aimotionlab" extension, several changes were made to the Skybrush server _other than the introduction of the extension_. This page discusses these changes. To this end, changes that are an obvious consequence of the extension's introduction (such as the extra settings relating to the extension is skybrushd.jsonc) will not be discussed.
## "Crazyflie" extension: exporting the broadcaster
As discussed in a [different wiki page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/Broadcasting-passive-objects'-pose-to-the-crazyflie-drones), in order for other extensions to be able to broadcast to the crazyflie drones, the crazyflie extension has to export the function it uses for this purpose. Since this was already discussed, we will not go into detail.
## Skyc files
Several changes were made to extend the functionality of Skyc files. Before looking at them, let's discuss what Skyc files are.

Skyc files (extension .skyc) are .zip files, which contain the information about a drone show. They contain metadata about the show in general, and the [light program](https://www.bitcraze.io/products/led-ring-deck/) and trajectory for each drone. Of course we are primarily interested in the trajectory, which is stored in a file called trajectory.json for each drone. The file contains a dictionary with the following keys:
* "version": currently only trajectories of version 1 are supported
* "points" the Bezier control points of the curve, which we will discuss before long
* "takeoffTime": the start time of the trajectory
* "landingTime": the end time of the trajectory
* "type": the representation type of the trajectory (new addition)

The value for "points" is a list of [Bézier control points](https://pomax.github.io/bezierinfo/). A curve given in Bézier control points will start at the first control point, end at the last control point, and fit into the polygon given by the control points, being tangential to its sides at its start and end. Since the curve is a series of such segments fitted together, the last point of a segment is the first point of the last segment, and therefore storing them both is not necessary. "points" looks like this:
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

## Adding POLY4D trajectory representation
Although this feature was already somewhat present, it was not fully supported in the Skybrush server. As mentioned [in a different wiki page](https://github.com/AIMotionLab-SZTAKI/skybrush-server/wiki/TCP-Server), the crazyflie drones have two trajectory representations: ["compressed", and "raw"](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/trajectory_formats/). The Skybrush server almost exclusively relied on the compressed format, based on Bézier curves. This is the reason Skyc files use Bézier curves in their trajectory.json files. As mentioned, the control points (coefficients) of Bézier curves have a much more tangible effect on the resulting curve than polynomial coefficients, since they each represent a 3D point in space. This means that however accurately we represent these points will be the accuracy of the resulting curve. In this case, this is millimeter accuracy and in terms of time, millisecond accuracy, which is fine in some cases, but may cause issues in controls that are very reliant on the continuity of the curve and its derivatives. To this end, we needed to use the raw representation in order to increase accuracy, at the cost of trajectories taking more space in the memory. 
<br>In the stock Skybrush version, the process of trajectory upload was the following:
```python
#in function upload_show():
trajectory = get_trajectory_from_show_specification(show) #TrajectorySpecification
...
await self._upload_trajectory_and_fence(
    trajectory, home, fence_config=self.driver.fence_config
)
```
This results in a TrajectorySpecification object, which reads the data in trajectory.json into its `_data`, and provides extra information about it through properties (such as a bounding box). This object can be passed to `_upload_trajectory_and_fence()`, which sets several trajectory-related parameters for the drone, such as home_position and landing height, but it's most important task is encoding the trajectory into a format which can be written in the drone's trajectory memory:

