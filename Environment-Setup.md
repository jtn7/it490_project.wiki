# Setting Up the Development Environment

This document outlines the process of running all the docker containers
needed for the complete project.

Make sure to *checkout* the branch that you want to run the environment for. The `development`
branch would be the one with the latest changes and `master` should be the latest production version.

See [Docker Footnotes](https://github.com/jtn7/it490_project/wiki/Docker-Footnotes) for information on docker commands and arguments.

Before you create any of the containers make sure pull the most updated images **once**
using:
```
docker pull jtn7/php-backend 
docker pull jtn7/php-apache
docker pull jtn7/rabbit
docker pull jtn7/db
docker pull mongo:4
```

> Note that `$PWD` in the sample commands should evaluate to the absolute path of
a directory that holds all the files in this repository.

Once you have created your containers **make sure to change the IP addresses** in `/back/rabbit/RabbitMQConnection`, `/back/databases/*`, and `/front/RPC` with the corresponding IP for the container. To find the IPs of the containers use:
`docker inspect bridge`.

## Contents
* [Database](#database)
	* [Docker Commands](#docker-commands-2)
* [Messaging](#messaging)
	* [Docker Commands](#docker-commands-3)
* [Frontend](#frontend)
	* [Docker Commands](#docker-commands-0)
* [Backend](#backend)
	* [Docker Commands](#docker-commands-1)

## Database

For our database layer, we are using two daemons: MySQL and MongoDB. MySQL is
responsible for holding our authentication data and our forums data. MongoDB is
responsible for holding users' characters and user meta storage/preferences
as well as things like notifications.

### Docker Commands

#### MySQL
Container Creation:
```
docker run --rm -d -e MYSQL_ROOT_PASSWORD=pass --name mydb jtn7/db
```

The above command creates the MySQL container and mounts the SQL script that
will create all the necessary tables and users. Use the below command to execute
the SQL script on the daemon.

```
docker exec -i mydb mysql -u 'root' -p'pass' < db/db.sql
```

Alternatively, you could mount the SQL script to the container using the `-v`
argument and run the above MySQL command (`mysql -u 'root' -p'pass' < db.sql`)
from inside the container's shell. To get access to the shell you can use the
command below.

```
docker exec -it mydb bash
```

#### MongoDB
Container Creation
```
docker run --rm -d -e MONGO_INITDB_ROOT_USERNAME=root -e MONGO_INITDB_ROOT_PASSWORD=pass --name mymongo mongo:4
```

The above command creates the mongo container and sets the root username and password.
> For the security audit this may be changed later.

## Messaging

This is the messaging layer that is made up of a RabbitMQ container that directs
messages from the frontend to the backend through various virtual hosts and
exchanges.

### Docker Commands

Container Creation:
```
docker run --rm -d -p 15672:15672 --name rabbit jtn7/rabbit
```

The above command creates the container for RabbitMQ and opens up the management
web portal on port `15672`. The default user for RabbitMQ has been removed for
security.

The admin user for the portal is `rabbitadmin` and the password is `pass`.

If there is a need to access the shell of this container, use:

```
docker exec -it rabbit sh
```

## Frontend

The front end is run from a php/apache container.

Current Pages:

* [Login](https://github.com/jtn7/it490_project/blob/development/front/login.php)
* [Signup](https://github.com/jtn7/it490_project/blob/development/front/signup.php)
* [Index](https://github.com/jtn7/it490_project/blob/development/front/index.php)
* [Character Creation](https://github.com/jtn7/it490_project/blob/development/front/createCharacter.php)
* [Forums](https://github.com/jtn7/it490_project/blob/development/front/forums.php)
* [Threads](https://github.com/jtn7/it490_project/blob/development/front/threads.php)
* [Thread Creation](https://github.com/jtn7/it490_project/blob/development/front/createThread.php)
* [Replies](https://github.com/jtn7/it490_project/blob/development/front/replies.php)

### Docker Commands

Container Creation:
```
docker run --rm -d $PWD/frontend.log:/var/log/dnd/frontend.log -v $PWD/front:/var/www/html/front/ -p 80:80 --name front jtn7/php-apache
```

The above command is used to create the container for the frontend files (located
in the `front/` directory).

The `-v` argument is used to mount (link) the files in the `front/` directory
from the VM to the `/var/www/html/front/` directory in the container.

The `-p` argument exposes port `80` from inside the container which is serving
HTTP access to the files located in `/var/www/html/` by default.

```
docker exec -it front bash
```

The above command will give you a bash shell inside the container.

## Backend

The backend receives messages from the frontend through RabbitMQ and passes the
message data to the database then sends the response back to the frontend. The
backend is split up into many PHP scripts which run in a loop. The backend makes
connections to RabbitMQ, MySQL, and MongoDB.

### Docker Commands

Container Creation:
```
docker run --rm -d -v $PWD/back:/step2/back -w /step2/back --name back jtn7/php-backend ./start.sh
```

The above command creates the container for the backend. By using
`./start.sh` as the container command, we run all the PHP scripts at once.

The `-w` argument changes the default working directory of the container. This
is so we can refer to `start.sh` using `./`.

```
docker run --rm -it -v $PWD/backend.log:/var/log/dnd/backend.log -v $PWD/back:/step2/back -w /step2/back --name back jtn7/php-backend sh
```

For more control over which scripts to run you can use the above command to
obtain a shell inside the container instead of running it in the background,
with `-d`, we use `-it` to attach the container's shell (`sh`) to our VM's
stdin/out.
