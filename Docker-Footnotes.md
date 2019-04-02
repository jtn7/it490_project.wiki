# Docker CLI Footnotes
The Docker command line interface (CLI) has many tools for operation as well as
configuration. Below is an explanation of some of them.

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

The `-p` option is used to bind the port of the VM to a port on the container.
Once a port is binded whatever is offered on that port can be accessed from
the default namespace of the VM and alternatively accessed outside of a VM
with port forwarding rules.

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

## Attaching STDIN/STDOUT to a Container

To access the shell of a container or to get an active core dump of a daemon
one needs to attach the standard input/output of the current shell to that
of the container.

To enter a shell on a container, use:

```docker exec -i -t CONTAINER_NAME```

The `-i` option to attach the standard input to the container and `-t` to
attach the standard output.

To see the current core dump of a container with a daemon running use:

```docker attach CONTAINER_NAME```


