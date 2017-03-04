All Kinann artificial neural networks (ANN) are feedforward neural networks configured for regression (vs. classification):

1. The **input layer** normalizes each input value to the interval [-1,1] using linear min/max mapping
1. The **hidden layer** by default is the identity map, which passes each of its inputs to the corresponding output unmodified. However, you can also customize each neuron in the hidden layer to perform complex processing. 
1. The **output layer**  weights and sums its inputs from the hidden layer. The output layer is essentially a [general linear model](https://en.wikipedia.org/wiki/General_linear_model).

<a href="https://github.com/firepick/kinann/wiki/images/ANN_Structure.png">
    <img src="https://github.com/firepick/kinann/wiki/images/ANN_Structure.png" height=300px></a>

### Symmetry
Kinann ANNs have the same number of inputs as outputs. 
Indeed, each input is paired with a corresponding output with which it is strongly correlated.
This symmetry lets us create the inverse for every ANN quite easily.

To see how this works, let's consider a Cartesian robot with three axes: x, y, and z.
Our robot won't be perfect (they never are), which means that when we move the
robot to (x,y,z), it will be somewhere close to but not exactly where we want it to be: (x',y',z').
We want, of course, to correct this error so that our robot works as we expect.
One approach might be to spend LOTS of money to upgrade our robot so that it has
beautifully machined titanium parts and exquisitely precise diamond bearing joints.
However, we are cheap and will just use software to do the same thing.  
Specifically, we rely on the symmetry of Kinann ANNs to calibrate our robot:


1. Train a neural network N that models our imperfect robot <code>N([x,y,z]) => [x',y',z']</code>
1. Create the inverse neural network <code>N<sup>-1</sup>([x',y',z']) => [x,y,z]</code>
1. Use the inverse neural network <code>N<sup>-1</sup></code> to calculate the corrected robot coordinates: [x",y",z"]

In fact, the inverse neural network <code>N<sup>-1</sup></code> directly gives us the corrected robot coordinates: 

<code>
   N<sup>-1</sup>([x,y,z]) => [x",y",z"])
</code>

### Input Layer
The input layer normalizes input values by mapping each input value to the interval [-1,1].
Since kinematic input variables are typically bounded between design-specific minimum and maximum
values, it is natural to scale and offset each input value to a normalized value in [-1,1].
Normalization is critical for ANN training convergence--without it, training often fails.

### Hidden layer
As shown in the above diagram, the hidden layer is at least as large as the input layer and 
consists of individually specifiable neurons whose functions are customizable. 
In particular, each hidden layer neuron function returns an expression string
that can be differentiated for training and
evaluated when the ANN is activated. By default, each hidden layer neuron 
has the identity function that returns the corresponding input expression:

1. <code>(eIn,i) => eIn[i]</code> 
1. <code>(eIn,i) => eIn[i]</code>
1. <code>(eIn,i) => eIn[i]</code>

The default hidden layer implements linear modeling. But we can upgrade our ANN
hidden layer for non-linear models, for example, models for quadratic errors. 
Notice that we have full access to all input variables,
which lets us write the functions for our new hidden layer neurons:

1. <code>(eIn,i) => eIn[i]</code>
1. <code>(eIn,i) => eIn[i]</code>
1. <code>(eIn,i) => eIn[i]</code>
1. <code>(eIn,i) => "(" + eIn[0] + "^2)" </code>
1. <code>(eIn,i) => "(" + eIn[1] + "^2)" </code>
1. <code>(eIn,i) => "(" + eIn[2] + "^2)" </code>

Although you can specify the hidden layer neuron function map via the `fmap` option of `createNetwork`,
you will rarely need to do so.
For example, the [Kinann Factory](Factory) class will automatically 
extend the hidden layer with quadratic hidden layer neurons
when you create a network with degree 2:

<code>var ann = factory.createNetwork(examples, {degree:2})</code>

### Output layer
The output layer is linear and not customizable. 
It computes the activation function for the network.

