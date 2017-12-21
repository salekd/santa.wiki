This section describes how to build a simple image classifier in Keras

https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html
https://gist.github.com/fchollet/0830affa1f7f19fd47b06d4cf89ed44d

ImageDataGenerator is able to infinitely read data in batches from a directory. The classes of the images are inferred from the directory structure. Further manipulations, such as rotation, can be applied to the images which comes handy when training on a limited dataset.
https://keras.io/preprocessing/image/


```
python detect_santa.py data/examples/santa_01.png
python detect_santa.py data/examples/manhattan.png
```

```
git clone https://github.com/openfaas/faas
```

```
docker swarm init
cd faas
./deploy_stack.sh
```

```
cd santa/faas-santa-detector
docker build -t faas-santa-detector .
```

```
faas-cli deploy --image faas-santa-detector --name faas-santa-detector
```

```
curl localhost:8080/function/faas-santa-detector --data-binary @../data/examples/santa_01.png
```

```
export DOCKER_ID_USER="salekd"
docker login
docker tag faas-santa-detector $DOCKER_ID_USER/faas-santa-detector
docker push $DOCKER_ID_USER/faas-santa-detector
```

https://hub.docker.com/r/salekd/faas-santa-detector/