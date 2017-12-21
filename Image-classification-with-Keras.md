This section describes how to build a simple image classifier in Keras

* https://www.pyimagesearch.com/2017/12/18/keras-deep-learning-raspberry-pi/
* https://www.pyimagesearch.com/2017/12/11/image-classification-with-keras-and-deep-learning/
* https://www.pyimagesearch.com/2017/12/04/how-to-create-a-deep-learning-dataset-using-google-images/


https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html
https://gist.github.com/fchollet/0830affa1f7f19fd47b06d4cf89ed44d

ImageDataGenerator is able to infinitely read data in batches from a directory. The classes of the images are inferred from the directory structure. Further manipulations, such as rotation, can be applied to the images which comes handy when training on a limited dataset.
https://keras.io/preprocessing/image/


```
python detect_santa.py data/examples/santa_01.png
python detect_santa.py data/examples/manhattan.png
```