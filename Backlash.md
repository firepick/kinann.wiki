### Non-linear
Backlash is non-linear. In a backlash world, `2+6-3 = 6`. And because backlash is non-linear,
we cannot control it with a linear controller. Specifically, the default Kinann neural network (KNN)
won't give us what we need on its own.

<a href="https://github.com/firepick/kinann/wiki/images/Backlash.png">
    <img src="https://github.com/firepick/kinann/wiki/images/Backlash.png" height=300px></a>

### Deadband
Backlash movement is characterized by a **deadband** where position does not change
in response to command input. The deadband is entered when movement is reversed (see above diagram).
Once in the deadband, there will be no movement until the cumulative position takes
the motion axis out of the deadband. 

Kinann handles backlash within the [[DriveFrame]] class, which automatically
creates ANNs to to model backlash error as well as corrections. All you have to
do is provide calibration examples for training.

<pre>
var frame = new DriveFrame(drives);
var trainExamples = frame.calibrationExamples(80);
...update trainingExample targets with actual positions...
frame.calibrate(trainExamples);
</pre>

Let's look at how a calibrated [[DriveFrame]] behaves.
Consider a 3-axis Cartesian robot with 1mm backlash on the X and Y axes but no backlash on the Z-axis.
To test backlash response, we'll position the calibrated [[DriveFrame]] as follows:

1. Start at position (9,9,9)
1. Advance in 0.1mm increments to (10,10,10)
1. Reverse direction of Y and Z axes
1. Continue moving in 0.1mm increments until X=10

This simple test will reveal several things:

* The X-axis has backlash, but we never enter the deadband since we never reverse the X-axis during the test (blue line).
* The Z-axis has no backlash, which means there is no deadband and the Z-axis reverses sharply and cleanly at position 10 (green line)
* The Y-axis has backlash and enters the deadband at position 10. Notice that the [[DriveFrame]] correction transitions smoothly through the deadband as the backlash accumulates and we exit the deadband once the backlash reaches 1mm (red line)

<a href="https://github.com/firepick/kinann/wiki/images/DeadbandTransition.png">
    <img src="https://github.com/firepick/kinann/wiki/images/DeadbandTransition.png" height=700px></a>

### DriveFrame
A [[DriveFrame]] is a collection of drive [Variables](Variable)
that together define the intrinsic position **state** of a robot.
For a 3-axis robot, we might have the following state variables:

* state[0]: x-drive position in millimeters
* state[1]: y-drive position in millimeters
* state[2]: z-drive position in millimeters

DriveFrame state is independent of robot geometry,
but together they determine extrinsic or "real world" position.
For example, knowing that a 3-axis robot is in DriveFrame state [10,20,30]
only helps us if we know the robot's current geometry.
Calibration gives us the relationship between intrinsic DriveFrame state
and extrinsic robot position.

Since backlash is intrinsic to each drive, we incorporate it into
the DriveFrame state as **deadband position**:

1. x-drive position in millimeters
1. y-drive position in millimeters
1. z-drive positionin millimeters
1. x-drive deadband position [-0.5,0.5]
1. y-drive deadband position [-0.5,0.5]
1. z-drive deadband position [-0.5,0.5]

DriveFrame automatically calculates deadband position using
hyperbolic tangent (tanh) function,
which has an abrupt but smooth transition from -1 to 1:

<a href="https://github.com/firepick/kinann/wiki/images/tanh_10x.png">
    <img src="https://github.com/firepick/kinann/wiki/images/tanh_10x.png" height=300px></a>

