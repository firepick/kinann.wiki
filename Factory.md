### Creating a Kinann network
There are many ways to create a Kinann [network]. The easiest way is to use the Kinann Factory
class.


### Methods

<dl>

<dt>Factory(axes,options={})</dt>
<dd>Create a Kinann factory for the given 
<pre>
[
    { minPos: 0, maxPos: 300 },
    { minPos: 0, maxPos: 200 },
    { minPos: 0, maxPos: 100 },
    { minPos: 0, maxPos: 360 }
]
</pre>
</dd>

</dl>


<dt>Factory.prototype.createNetwork = function(options={}) </dt>
<dt>Factory.prototype.inverseNetwork = function(network, options={}) </dt>
<dt>Factory.prototype.createExamples = function(options={}) </dt>

