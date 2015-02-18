After creating the dataset configuration and the network architecture, training can now begin.
Start the *trainNetwork* utility from the command line:
```
./trainNetwork dataset.set network.net
```

*trainNetwork* will now read the configuration data and check the dataset. If everything is working correctly,
the command prompt will appear:
```
INF [ Trainer::Trainer(60) ] Training settings: LR: 0.0001, GM: 0.003, EX: 0.75 [...]
INF [ main(161) ] Enter "help" for information on how to use this program
 >
```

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
