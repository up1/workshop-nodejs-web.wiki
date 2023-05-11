# Install software

## Docker
```
$sudo apt-get update
$sudo apt install docker.io
$sudo apt-get install docker-compose-plugin

$sudo docker version
$sudo docker run hello-world

$docker compose version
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
