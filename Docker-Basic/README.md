## what is Docker?
  Docker is a tool that allow us to runs applocation inside containers .it  packages the application with its the dependencies so that the application can run works the same accross different environments.

## what is container?
  A container is a running instance of a Docker image that packages the application and its dependencies in an isolated environment.
  
## what is image?
  A docker image is a read-only template used to create containers ,containing application and it's dependencies.

## what is Docker file ?
  A docker file is a text file which conatiains step by step instructions to create a docker image.

```bash
FROM python:3.10
WORKDIR /app
COPY . .
RUN pip install flask
CMD ["python", "app.py"]
  ```
## Basic commands

  docker version 
  ```bash
  docker --version
  ```
  Docker Image
  ```bash
  docker image pull image
  docker image ls
  docker image rm IMAGE_ID
```
  Docker Container
  ```bash
  docker run IMAGE-NAME
  docker run -d IMAGE-NAME
  docker run -d -p 80:80 IMAGE-NAME
  docker ps
  docker ps -a
  docker stop CONTAINER_ID
  docker start CONTAINER_ID
  docker restart CONTAINER_ID
  docker rm CONTAINER_ID
```
  Docker Build
  ```bash
  docker build -t imagename:tag
  ```
  Docker exec and log
  ```bash
  docker exec -it CONTAINER_ID /bin/bash
  docker logs CONTAINER_ID
  docker inspect CONTAINER_ID
  ```
  Docker Network
  ``bash
  docker network ls
  docker network create mynetwork
  docker network rm mynetwork
 ```
  Docker Volumes
  ```bash
  docker volume ls
  docker volume create myvolume
  docker volume rm myvolume
  ```
  Docker push
  ```bash
  docker push username/imagename
  ```
   Docker Tag
  ```bash
   docker tag image username/image
  ```
  
  



  
