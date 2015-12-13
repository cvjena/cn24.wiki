After creating the dataset configuration and the network architecture, training can now begin.
Start the *trainNetwork* utility from the command line:
```
./trainNetwork dataset_config.set network.net
```

*trainNetwork* will now read the configuration data and check the dataset. If everything is working correctly,
the command prompt will appear:
```
INF [ Trainer::Trainer(60) ] Training settings: LR: 0.0001, GM: 0.003, EX: 0.75 [...]
INF [ main(161) ] Enter "help" for information on how to use this program
 >
```

## Experimental setup
CN24 automatically looks for a `csv` folder and writes all statistics to a CSV file while training or testing.
You can change the name of the file using the `set experiment name` command as follows:
```
 > set experiment name=my_first_segmentation
```

This will create a file `my_first_segmentation.csv` in the `csv` folder. If it doesn't exist, CN24 will not
write a CSV file.

## Training and Testing
To train the network for a number of epochs (one epoch is the number of iterations specified in the network configuration), use the `train` command like this:
```
 > train epochs=1
```

You can omit the `epochs` parameter if you want to train for one epoch only. CN24 will report performance data
for every epoch, but you may want to validate the training by iterating through the validation dataset. To do
this, use the `test` command:
```
 > test
```

If you want to take a break or the training is complete, you can save the current weights using the `save` command:
```
 > save file=work.Tensor
```

### Fine-tuning
Training a network from scratch takes a very long time. For complex datasets, it can take tens of hours.
Fine-tuning a pre-trained model can save time because the weights of the early layers may be appropriate
for many different tasks.
Load a pre-trained model using the `load` command:
```
 > load file=work.Tensor last_layer=10
```
If the model you are loading has a different architecture in later layers, you can use the `last_layer`
parameter to specify the *layer id* of the last layer that should load its weights
from the file. The *layer id* is the internal number of the layer. Examine the output of *trainNetwork* to
find the correct value.
