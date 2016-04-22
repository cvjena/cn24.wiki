CN24 ships with a very simple pre-trained model for urban scene understanding. For training, we used the [LabelMeFacade dataset](http://www.inf-cv.uni-jena.de/Group/Staff/Former+Members/Dr_+Bj%C3%B6rn+Fr%C3%B6hlich-p-54/LabelMeFacade+Database.html). You can use this model for fine-tuning as well, but in this short demonstration we will use it to classify images!

First, clone CN24 into a new directory. Make sure that libjpeg is installed on your machine and run the demo
script from the source folder:
```
$ ./compile-and-test.sh
```

This script will compile CN24 and download a sample image from the [eTRIMS](http://www.ipb.uni-bonn.de/projects/etrims/) dataset.
If everything worked correctly, your should have a file `output3.jpg` in the `build` directory.
Its contents should look like this:
![Sample 3](http://cabrust.github.io/clpublic/output3.png)