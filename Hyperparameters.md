## Learning Rate
CN24 uses a variable learning rate during training. The formula used is the following:

    lr(n) = lr0 * (1 + g * n) ^ -q

This formula involves a number of variables and hyperparameters, including:
* `n`, the number of the current iteration.
* `lr0`, the initial learning rate. Use `lr=` in the network configuration.
* `g`, a coefficient that determines the slope of the variable learning rate. Use `gamma=` in the network
configuration.
* `q`, an exponent that determines the shape of the variable learning rate curve. Use `exponent=` in the
network configuration.

## Regularization
CN24 supports both L1 and L2 regularization. See the following example for a configuration that enables
regularization:
```
l1=0.001
l2=0.0005
```