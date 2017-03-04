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
A [Kinann DriveFrame](DriveFrame) is a collection of driven axes, or simply, **drives**, that
form a reference frame and coordinate system that uniquely specifies the 
self-relative position of a robot. Although DriveFrame coordinates may 
coincide with real-word coordinates, a DriveFrame is primarily an internal coordinate 
system. For example, a DriveFrame position of [1,2,3] will uniquely determine
the position of each drive even if the robot changes shape due to thermal expansion
or mechanical misalignment. 
Although DriveFrame coordinates are directly convertible to motor coordinates 
such as microsteps, DriveFrame coordinates are normally in millimeters or degrees
and provide the higher level of control abstraction needed for calibration.  
