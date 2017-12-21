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