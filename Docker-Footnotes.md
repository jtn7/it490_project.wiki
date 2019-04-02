# Docker CLI Footnotes
The Docker command line interface (CLI) has many tools for operation as well as
configuration. Below is an explanation of some of them.

See the full [Docker CLI documentation](https://docs.docker.com/engine/reference/commandline/cli/)
for more detailed information.

**Contents:**
* [Docker CLI Footnotes](#docker-cli-footnotes)
    * [Creating Containers](#creating-containers)
        * [Container Options](#container-options)
    * [Starting & Stopping Containers](#starting-and-stopping-containers)
    * [Listing Containers](#listing-containers)
    * [Deleting Images & Containers](#deleting-images-and-containers)
    * [Attaching STDIN & STDOUT to a Container](#attaching-stdin-and-stdout-to-a-container)
    * [Updating Docker Images](#updating-docker-images)

## Creating Containers

[Docker `run` reference](https://docs.docker.com/engine/reference/run/)
```
docker run [OPTIONS] IMAGE[:TAG] [COMMAND] [ARGS...]
```

The above command is used to create a container from a given `IMAGE`.
The command can be given `OPTIONS` to set things like exposed ports, volume
mountings, and much more.

### Container Options

The `--rm` option can be used to delete a container once it is stopped:

The `-d` option is used to run in the background while the `-it` option is
used to run the container in the foreground. If neither is specified, the
`IMAGE` decides instead. 

The `-v` option is used to mount a volume onto the container. A volume can
either be created explicitly using `docker volume create` or implicitly using
the format `-v VM_PATH:CONTAINER_PATH` (each path must be absolute and not
relative).

The `-w` option changes the default working directory of the container. This
option is usually set in the image.

The `-e` option is used to set environment variables inside the container. An
image may use specifically named environment variables for easy container
configuration.

The `-p` option is used to bind the port of the VM to a port on the container
in the form of `-p VM_PORT:CONTAINER_PORT`. Once a port is binded whatever is
offered on that port can be accessed from the default namespace of the VM and
alternatively accessed outside of a VM with port forwarding rules.

The `--name` option is used to give a name to the container. This is useful
for when you want to start or stop a container. If you do not provide a
name for the container, a name will be generated. With other docker commands,
you can refer to a specific container using its name or hash.

## Starting and Stopping Containers

To stop a container use:
```
docker stop CONTAINER_NAME
```

A *persisted* container can be started from a stopped state by using:
```
docker start CONTAINER_NAME
```

> Where `CONTAINER_NAME` is the name set on the container through the `--name`
argument.

## Listing Containers
### Running Containers

To list the currently running containers, use:
```docker ps```

### All Containers

To list containers running and non running containers, add the argument `-a`:
```docker ps -a```

## Deleting Images and Containers

If you are creating a new container an old container can be deleted to free
up disk space, keep the persisted container list clean, and free up a name
that may have been assigned to the container.

To delete a container, use:
```docker rm CONTAINER_NAME```

> As mentioned earlier in the options section, if a name was not assigned to
a container at the time of creation, docker will generate a name and a hash
for the container. The name or hash can be used to refer to a specific
container

Images can tend to be large, especially if they are based on a distro
that is not alpine Linux. 

To delete an image, use:
```docker image rm IMAGE_NAME```

> Images also have a hash and can be referred to that way as well.

## Attaching STDIN and STDOUT to a Container

To access the shell of a container or to get an active core dump of a daemon
one needs to attach the standard input/output of the current shell to that
of the container.

To enter a shell on a container, use:
```docker exec -it CONTAINER_NAME```

The `-i` option to attach the standard input to the container and `-t` to
attach the standard output.

To see the current core dump of a container with a daemon running use:
```docker attach CONTAINER_NAME```

## Updating Docker Images

In the event that a container's image is updated on
[Docker Hub](https://hub.docker.com), a container may need to be deleted
and created again using the updated image.

The custom images made for the containers in this project are:

* [jtn7/php-apache](https://cloud.docker.com/u/jtn7/repository/docker/jtn7/php-apache)
    * [Dockerfile](https://github.com/jtn7/it490_project/blob/development/front/php-apache.dockerfile)
* [jtn7/php-backend](https://cloud.docker.com/u/jtn7/repository/docker/jtn7/php-backend)
    * [Dockerfile](https://github.com/jtn7/it490_project/blob/development/back/php-backend.dockerfile)
* [jtn7/db](https://cloud.docker.com/u/jtn7/repository/docker/jtn7/db)
    * [Dockerfile](https://github.com/jtn7/it490_project/blob/development/db/db.dockerfile)
* [jtn7/rabbit](https://cloud.docker.com/u/jtn7/repository/docker/jtn7/rabbit)
    * [Dockerfile](https://github.com/jtn7/it490_project/blob/development/rabbit/rabbit.dockerfile)

To pull down the updated docker image, use:
```docker pull IMAGE```

> Where `IMAGE` is the name of the image
