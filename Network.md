### Kinann Network Architecture
A Kinann neural network (KNN) comprises several layers organized as a simple feed-forward pipeline:

1. **Input Layer:** specifies number of inputs as well as input normalization. E.g., the KNN for a simple 3-axis Cartesian robot would have 3 inputs each normalized to [-1,1].
1. **MapLayer (optional):**  introduces polynomial inputs as required. E.g., a MapLayer can introduce x^2, y^2 and z^2 inputs for the remainder of the network.
1. **Hidden layer(s):** Although Kinann does support the addition of traditional sigmoid activation hidden layers, it takes a very long time to train sigmoid layers to the high levels of precision required for robots (e.g. 1 part in 10000). Typical Kinann ANNs tend to rely solely on weighted output layers with linear activation.
1. **Output Layer:** computes the relationship of all preceding inputs to the target outputs.  Since Kinann ANNs are used for error modeling, the number of output will typically be the same as the number of inputs. You could, of course, add more outputs as you require.

This simple sequential KNN architecture has a number of key advantages over a traditional sigmoid-perceptron neural network:

* **training speed:** a pre-trained Kinann network can be re-trained to adapt to new conditions in well under a second.
* **small training set:** as few as 12 calibration examples are sufficient to calibrate a kinematic model with linear errors (e.g., 3-axis Cartesian).
* **precision:** a 3-axis Cartesian Kinann network can model errors with 0.01mm precision over 200mm.

### Methods

<dl>

<dt>Network.prototype.toJSON()</dt>
<dd>Return network serialization object. Best results are obtained by pre-training network on ideal kinematics for target machine prior to calling method.</dd>

<dt>Network.fromJSON(json)</dt>
<dd>Return a new network created by deserializing JSON string.</dd>

<dt>Network.normalizeInput(examples, options?)</dt>
<dd>Set input normalization from boundary examples (e.g., two vertices of movement cube volume). Input normalization is critical for pre-training.</dd>

<dt>Network.initialize(weights?, options?)</dt>
<dd>Initialize network with random weights required for training.</dd>

<dt>Network.compile(exprsIn?, options?)</dt>
<dd>Compile network into Javascript functions to support activation and training. Input expression vector is symbolic (e.g., ["x0", "x1"]) and will default to appropriate values. </dd>

<dt>Network.activate(input, target?)</dt>
<dd>Return output data vector resulting from network activation for given `input` data vector. For activation during training, the `target` data vector must also be provided to enable back-propagation required for KNN learning.</dd>

<dt>Network.train(examples, options?)</dt>
<dd>Train network using given vector of examples each having `input` data vector and corresponding `target` data vector. See [[Training]]</dd>

<dt>Network.propagate(learningRate)</dt>
<dd>Apply weight changes calculated by gradient descent equations for most recent training activation.</dd>

</dl>
