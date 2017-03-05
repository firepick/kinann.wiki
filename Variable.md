The `Variable` class defines random variables for use as [[DriveFrame]] drive axes.

### Examples

Create a [[DriveFrame]] input Variable with uniform distribution for an x-drive that can move between 0 and 200 millimeters:

* `var xDrive = new Variable([0,200],Variable.UNIFORM);`
* `var xDrive = new Variable([0,200]);`

Create a [[DriveFrame]] input  Variable with uniform distribution for ambient temperature that can vary between 50 and 110) degrees:

* `var ambient = new Variable([50,110],Variable.UNIFORM);`
* `var ambient = new Variable([50,110]);`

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
