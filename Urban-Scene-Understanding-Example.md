CN24 ships with a very simple pre-trained model for urban scene understanding. For training, we used the [LabelMeFacade dataset](http://www.inf-cv.uni-jena.de/Group/Staff/Former+Members/Dr_+Bj%C3%B6rn+Fr%C3%B6hlich-p-54/LabelMeFacade+Database.html). You can use this model for fine-tuning as well, but in this short demonstration we will use it to classify images!

First, [build CN24](https://github.com/cvjena/cn24/wiki/Building-CN24) with the JPEG option. Copy the files
in the *example* folder into your build directory. From there, run our script to download the example image:
```
$ ./download_examples.sh
```

Now, simply run the *classifyImage* tool:
```
$ ./classifyImage labelmefacade.set labelmefacade.net lmf_pretrained.Tensor sample3.jpg output3.jpg
```

If everything worked correctly, your output should look like this:
![Sample 3](http://clrokr.github.io/clpublic/output3.png)