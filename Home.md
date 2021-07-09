https://docs.docker.com/get-started/#docker-concepts

Udemy - Docker and Kubernates - Complete Guide

Docker Ecosystem : 
* Docker Client
* Docker Server 
* Docker Machine
* Docker Images
* Docker Hub
* Docker Compose

* Image : Single File consists of Dependencies and configuration required to run program
* Container : Instance of Image, runs a Programs

Docker for Windows -
* Docker Client - Nothing but CLI connects to Docker Server(Docker Daemon) - Docker server Tool responsible for creating images and running containers 

Kernal 
* Software Process which governs the access between software and Hardware

Dockerfile -> Docker client -> Docker Server (Heavy lift operation)

Steps for Docker Image
* Specify base Image
* Run some commands to install the programs 
* Specify the command to run the programs

FROM alpine

RUN apk add --update redis

CMD ["redis-server"]