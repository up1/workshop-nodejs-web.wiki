# Install software on Ubuntu

## Docker
```
$sudo apt-get update

$sudo apt install docker.io
$sudo apt-get install docker-compose-plugin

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

[Install Docker compose](https://docs.docker.com/compose/install/linux/#install-the-plugin-manually)
```
$DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
$mkdir -p $DOCKER_CONFIG/cli-plugins
$curl -SL https://github.com/docker/compose/releases/download/v2.17.3/docker-compose-linux-x86_64 -o $DOCKER_CONFIG/cli-plugins/docker-compose
$chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose
$sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

$docker compose version
```
