The `Variable` class defines random variables for use as [DriveFrame] drive axes.

### Examples

Create a Variable for an x-drive that can move between 0 and 200 millimeters:

* `var xDrive = new Variable([0,200],Variable.UNIFORM);`
* `var xDrive = new Variable([0,200]);`

### Properties

<dl>
    <dt>min</dt> <dd>Minimum value</dd>
    <dt>median</dt> <dd>Median value</dd>
    <dt>max</dt> <dd>Maximum value</dd>
    <dt>distribution</dt> <dd>"uniform" or "discrete"</dd>
    <dt>values</dt> <dd>representative values</dd>
</dl>

### Methods

<dl>
    <dt>Variable(values, distribution)</dt>
    <dd>Constructor</dd>
    <dt>prototype.sample()</dt>
    <dd>Sample random value from variable distribution</dd>
</dl>
