### Non-linear
Backlash is non-linear. In a backlash world, `2+6-3 = 6`. And because backlash is non-linear,
we cannot control it with a linear controller. Specifically, the default Kinann artificial neural network (ANN)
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
output is fed back in as input. RNNs are also more complicated than a simple feed-forward neural networks.

**Option B: Use a non-linear external kinematic model track deadband state.** The external kinematic model 
can provide non-linear input to a standard Kinann network. The downside of this approach is that we
won't be able to train the external kinematic model automatically while training our ANN.
