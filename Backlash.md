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
creates KNNs to to model backlash error as well as corrections. All you have to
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
    <img src="https://github.com/firepick/kinann/wiki/images/DeadbandTransition.png" weight=700px></a>

### deadbandScale
In the example from the previous section, you may have noticed that the backlash response of a calibrated [[DriveFrame]] isn't perfect.
In particular, the deadband transition of 1mm happens over ~0.4mm, which is impossible.
In other words, you can calibrate a [[DriveFrame]] to handle backlash, but it may not hehave exactly
like your robot within the deadband region. You have several options:

* **Stay out of the deadband.** Avoid tiny path reversals in your application. For a solderpaste robot this would entail not pasting dots closer than the backlash distance. Since Cartesian backlash typicallly is sub-millimeter, this option may be simple and effective.
* **Tune the deadband.** The [[DriveFrame]] **deadbandScale** option controls the speed of the deadband transition. By default, it is set to 3.  Increase the deadbandScale to shrink the deadband transition. Decrease the deadbandScale to increase the deadband transition.
* **Accept the default deadband** which is tuned for a deadband of 0.4mm, a reasonable value for DIY Cartesian belt drives.
* **Tighen your belt drives.** If you have excessive backlash, tightening a loose belt will reduce backlash  and that may be just enough to get your machine's behavior to match the default [[DriveFrame]] deadband model.

Depending on need, future Kinann releases may handle deadband scaling automatically. 
Currently, you can accept the default deadbandScale or adjust it manually.
