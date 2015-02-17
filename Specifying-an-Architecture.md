For maximum flexibility without creating further dependencies, CN24 uses its own language to specify neural network architectures. 

To design a new network architecture, create an empty file (preferred extension: _.net_).

## Adding Layers
Layers are specified one at a time, in the order in which they are evaluated during a forward pass.
There are several types of layers supported by CN24, each with their own set of parameters.
You can add your own layers to the language by modifying the [code](https://github.com/cvjena/cn24/blob/master/src/factory/ConfigurableFactory.cpp#L75).

In general, a layer is specified by a single line beginning with a question mark, followed by the type of
layer and an optional list of parameters:
```
?layer_type param1=a param2=b
```
### Convolutional Layers
In fully convolutional network, these layers are the only layers that have weights.
These connection weights are many three-dimensional convolution kernels used in a "valid" type convolution.
Convolutional layers are specified using the following command:
```
?convolutional size=5x5 kernels=8
```
The _size_ parameter describes the dimensions of the individual convolution kernels.
The third dimension is setup automatically because it needs to match the previous layer.
_kernels_ specifies the number of individual three-dimensional convolution kernels in the layer.
This is the number of feature maps coming out of the layer.

_Note:_ Using odd numbers in the _size_ parameter is preferred because it leads to receptive fields with
even dimensions which are easier to process. However, this is not enforced by CN24.

There is a special command for convolutional layers with 1x1 kernels:
```
?fullyconnected neurons=100
```
In a network processing individual patches, a 1x1 convolutional layer would be equal to a fully connected
layer. The _neurons_ parameter corresponds to the _kernels_ parameter of the convolutional layer.

### Maximum Pooling Layers
Spatial pooling layers divide their input into equally sized regions.
Each output pixel represents the region through its value. Maximum pooling uses the maximum to represent a
region. The pooling is applied to each feature map separately. Maximum pooling layers are specified
using the following command:
```
?maxpooling size=2x2
```

### Nonlinearities
CN24 supports the most common nonlinear activation functions. Use one of the following commands to add a
nonlinearity layer:
```
?relu
?sigm
?tanh
```