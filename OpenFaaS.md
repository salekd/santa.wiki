This section describes how to build and deploy a microservice for detecting Santa. The solution is based on **OpenFaaS**, an open-source package for serveless functions as a service.

https://www.openfaas.com/

The function used here classifies images based on the Keras model described here:
https://github.com/salekd/santa/wiki/Image-classification-with-Keras



***
### Build and deploy a serverless function

Get the OpenFaaS code

```
git clone https://github.com/openfaas/faas
```

and deploy the FaaS stack with Docker Swarm.

```
docker swarm init
cd faas
./deploy_stack.sh
```

Build the Santa detector serverless function

```
cd santa/faas-santa-detector
docker build -t faas-santa-detector .
```

and deploy.

```
faas-cli deploy --image faas-santa-detector --name faas-santa-detector
```

The image can be uploaded to Docker Cloud.

```
export DOCKER_ID_USER="salekd"
docker login
docker tag faas-santa-detector $DOCKER_ID_USER/faas-santa-detector
docker push $DOCKER_ID_USER/faas-santa-detector
```

The image can be downloaded from https://hub.docker.com/r/salekd/faas-santa-detector/



***
### Example usage

Use `curl` commands for inference. The following two examples

```
curl localhost:8080/function/faas-santa-detector --data-binary @../data/examples/santa_01.png
curl localhost:8080/function/faas-santa-detector --data-binary @../data/examples/manhattan.png
```

will return the following results, respectively.

```
{"detected_objects": [{"score": 1.0000, "class": "santa"}, {"score": 0.0000, "class": "not_santa"}]}
{"detected_objects": [{"score": 0.0053, "class": "santa"}, {"score": 0.9947, "class": "not_santa"}]}
```