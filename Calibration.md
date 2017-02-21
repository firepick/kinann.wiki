### Using Kinann networks for calibration
Kinann provides a general solution for the challenge of kinematic calibration.
With Kinann, you can create and train an artificial neural network (ANN) that will correct measured errors
with these simple steps:

1. Identify the input variables that affect positioning
1. Create a neural network that models the measured error (<code>measuredNet</code>)
1. Compute the inverse neural network that corrects the measured error (<code>calibratedNet</code>)

### Identify input variables
Define an input variable for each independent axis of motion. E.g., a 4-axis XYZ Cartesian robot
with a rotational A-axis, will need at least four input variables.
These four input variables are enough to handle Y-axis skew as well as bed leveling.
For simplicity, we'll omit additional input variables you might add later to account for 
things like backlash:

<pre>
    var xyza = [
        {minPos: 0, maxPos: 300}, // x-axis
        {minPos: 0, maxPos: 200}, // y-axis
        {minPos: 0, maxPos: 10}, // z-axis
        {minPos: 0, maxPos: 360}, // a-axis
    ];
    var factory = new Kinann.Factory(xyza);
</pre>

### Train measurement ANN to model your robot
Use the Kinann.Factory from the previous step to 
inititialize the <code>measuredNet</code> with an identity transform ANN.
You will train the identity ANN to model your robot by measuring the error
for each of a set of provided training examples:

<pre>
    var examples = null; // provided training examples
    var measuredNet = factory.createNetwork({
        onExamples: (trainingExamples) => (examples = trainingExamples) 
    });
</pre>

The provided examples are for the identity transforms. You will need to change 
the provided target values for each example:

<pre>
measuredNet = [...{
    input:[300, 200, 10, 360],    
    target:[300, 200, 10, 360]
}...]
</pre>

Replace each provided target with measured output.
If no information is available, simply leave the entry unchanged 
(e.g., target[3] for the A-axis).

<pre>
measuredNet = [...{
    input:[300, 200, 10, 360], // measure error at this position   
    target:[measured0, measured1, measured2, 360] // provide measured data
}...]
</pre>

Train the measurement ANN to model your robot:

<pre>
    measuredNet.train(trainingExamples);
</pre>


### Create and use correction ANN to move your robot
The correction ANN is simply the inverse of the measured ANN:

<pre>
    var calibratedNet = factory.inverseNetwork(measuredNet);
</pre>

Use <code>activate()</code> to determine how to move your robot
so that it goes to desired position:

<pre>
    var myRobotPos = calibratedNet.activate(desiredPos);
</pre>

### Examples

* [Factory unit tests](https://github.com/firepick/kinann/blob/master/test/Factory.js) provides an example ("Train Kinann network to correct Y-axis skew") of training a correction ANN to correct Y-axis skew

