Welcome to the Kubernetes wiki!

Some important docker commands and concepts

Docker is a system to build self contained versions of a Linux operating system running on your machine. 

https://docs.docker.com/engine/getstarted/

installation
------------

Follow the instructions here to install docker on ubuntu.

https://docs.docker.com/engine/getstarted/linux_install_help/

To verify your installation type 

    docker run hello-world 

create a docker group to allow launching containers without sudo
-----------------------------------------------------------------

https://docs.docker.com/engine/installation/linux/ubuntulinux/#/create-a-docker-group

    sudo groupadd docker
    sudo usermod -aG docker vikasraykar


clean up
---------

List all the container

    docker ps -a

The command docker ps shows only currently running containers. 

Delete all containers
    
    docker rm $(docker ps -a -q)

Delete all images

    docker rmi $(docker images -q)

To remove "Exited" containers

    docker rm -f $(docker ps -a |grep Exited|awk '{print $1}')

To remove "None" images
    
    docker rmi $(docker images |grep Exited|awk '{print $3}')

If you are getting "ERROR: could not find an available, non-overlapping IPv4 address pool among the defaults to assign to the network"

    docker network ls
    docker network prune 

container
----------
Docker allows you to run applications inside containers. Running an application inside a container takes a single command: docker run.

    docker run ubuntu:14.04 /bin/echo 'Hello world'

An image is a filesystem and parameters to use at runtime. It doesn’t have state and never changes. 

A container is a running instance of an image. 

interactive container
----------------------
Interactive container runs in the foreground.

    docker run -i -t ubuntu:14.04 /bin/bash
    docker run -i -t cognitive_fashion:dev /bin/bash

daemonized container
---------------------
Daemonized container runs in the background.

    docker run -d ubuntu:14.04 /bin/sh -c "while true; do echo hello world; sleep 1; done"

The docker ps command queries the Docker daemon for information about all the containers it knows about.

    docker ps -l 
    docker logs mad_stallman
    docker stop mad_stallman

build
------

    docker build -t lingvist .
    docker images
    docker run -i -t lingvist /bin/bash


    docker push ouruser/sinatra
    docker pull lingvist
    docker rmi training/sinatra


running a web application in docker
--------------------------------------

    docker run -d -p 80:5000 training/webapp python app.py

The -p flag tells Docker to map any required network ports inside our container to our host. This would map port 5000 inside our container to port 80 on our local host.

    docker port nostalgic_morse 5000
    docker top nostalgic_morse
    docker stop nostalgic_morse
    docker start nostalgic_morse
    docker rm nostalgic_morse

data volume
-----------

    docker run -d -P --name web -v /webapp training/webapp python app.py

Mount a host directory as a data volume

    docker run -d -P --name web -v /src/webapp:/opt/webapp training/webapp python app.py

Creating and mounting a data volume container

    docker create -v /dbdata --name dbdata training/postgres /bin/true
    docker run -d --volumes-from dbdata --name db1 training/postgres

links