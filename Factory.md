### Creating a Kinann network
There are many ways to create a Kinann [network]. The easiest way is to use the Kinann Factory
class.


### Methods

<dl>

<dt>Factory(vars,options={})</dt>
<dd>Create a Kinann network factory with the given input variables.
Most variables will correspond to robot drive axis or real world planning coordinates.
However, variables can also be used for other critical state inputs that
affect posiioning. For example, you can represent drive backlash 
as [-1,+1] binary input variables.
<pre>
var axes = [
    { minPos: 0, maxPos: 300 }, // x-axis
    { minPos: 0, maxPos: 200 }, // y-axis
    { minPos: 0, maxPos: 100 }, // z-axis
    { minPos: 0, maxPos: 360 }, // a-axis
    { minPos: -1, maxPos: 1 }, // x-axis movement direction
    { minPos: -1, maxPos: 1 }, // y-axis movement direction
    { minPos: -1, maxPos: 1 }, // z-axis movement direction
]
var factory = new Factory(axes);
</pre>
</dd>

<dt>Factory.prototype.createNetwork = function(options={}) </dt>
<dd>
Create a linear neural network pre-trained for the identity transform (i.e., output = input).
Identity networks are ideal for calibration since they are quickly re-trained to
correct measured error. You can also customize <code>createNetwork()</code> method to create
quadratic networks, networks with custom transforms, etc.
</dd>

<dt>Factory.prototype.inverseNetwork = function(network, options={}) </dt>
<dd>
Create a neural network trained to be the inverse function of the given network.
The inverse network implements kinematic error correction.
</dd>

<dt>Factory.prototype.createExamples = function(options={}) </dt>
<dd>
Create ANN training examples. By default, <code>createExamples()</code> will
create training examples for a linear network that models the identity transform. 
You can also create examples for custom transforms and polynomial neural networks.
Note that higher order polynomials do require more examples, which complicates
calibration. Use linear neural networks when possible.
</dd>

</dl>
