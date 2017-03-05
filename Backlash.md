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
the motion axis out of the deadband. To model and control backlash, we need to 
model the deadband. Let's consider some options.

**Option A: Use a Recurrent Neural Network (RNN).** A RNN can handle temporal sequences since a portion of the
output is fed back in as input. RNNs are also more complicated than simple feed-forward neural networks.

**Option B: Track deadband state with a non-linear external kinematic model.** An external kinematic model 
can track and provide non-linear input to a standard KNN. The downside of this approach is that we
won't be able to train the external kinematic model automatically while training our KNN.

General neural networks tend to be rather compute intensive and perform best on system with built-to-purpose 
ANN hardware accelaration. In contrast, KNNs are tiny and nimble--a KNN is trainable on everyday computers.
This is important when considering our options, because Option A is more compute intensive that Option B.
In addition, we will need an external kinematic model anyhow to handle things such as calculating
the number of stepper pulses to send, etc. Taken together, these two considerations
prompt us to choose Option B.

### DriveFrame
A [Kinann DriveFrame](DriveFrame) is a collection of drive [Variables](Variable)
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

