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
In principle, we could define the self-relative or intrinsic position of a
robot by microstep position of each of its stepper motors.
In practice, for calibration we are more interested in millimeters or
degrees than microsteps.
A [Kinann DriveFrame](DriveFrame) is a collection of driven axes, or simply, **drives**, that
form a reference frame and coordinate system that uniquely specifies the 
intrinsic robot position. 
Although DriveFrame coordinates may 
coincide with real-word or extrinsic coordinates, 
a DriveFrame is primarily an internal coordinate 
system. 
In particular, a DriveFrame position of [1,2,3] will uniquely determine
the position of each drive even if the robot changes shape due to thermal expansion
or mechanical misalignment. 

With DriveFrame coordinates in hand, we can define calibration as the process
of computing a two-way mapping (bijection)
between intrinsic DriveFrame coordinates and extrinsic real world coordinates.
For a 3-axis Cartesian robot, our DriveFrame state coordinates are:

1. x-drive position 
1. y-drive position
1. z-drive position

For a 3-axis Cartesian robot with backlash, we can easily incorporate deadband
state into the DriveFrame state coordinates:

1. x-drive position 
1. y-drive position 
1. z-drive position
1. x-drive deadband position [-0.5,0.5]
1. y-drive deadband position [-0.5,0.5]
1. z-drive deadband position [-0.5,0.5]

Notice that deadband position has a range of 1 and a mean of 0. This allows
us to use the hyperbolic tangent (tanh) to model deadband kinematics.
The tanh function is a sigmoid function with a smooth transition from -1 to 1.
Applying tanh to the position change for each axis gives us the "deadband delta",
which we can add to the existing deadband value:

<pre>
posDelta = newPos - oldPos;
deadbandNew = tanh(deadbandScale * posDelta);
deadbandNew = min(0.5,max(deadbandOld+deadbandNew,-0.5));
</pre>

The deadbandScale is preset to 10 and controls the steepness of the tanh transition
between -1 and 1. If we had chosen Option A, the deadbandScale would have been
calculated by our RNN. With Option B, deadbandScale is set manually, but the
default value should work for most machines.

