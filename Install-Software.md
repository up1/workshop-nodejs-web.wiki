# Install software

## Docker
```
$sudo apt install docker.io

$sudo docker version
$sudo docker run hello-world
```

[Run docker with non-root user](https://docs.docker.com/engine/install/linux-postinstall/)
```
$sudo groupadd docker
$sudo usermod -aG docker $USER
$newgrp docker

$sudo service docker start
$docker version
$docker run hello-world
```
