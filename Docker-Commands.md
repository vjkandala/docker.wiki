* docker run imageName commands ex : docker run busybox ls - displays package structure, docker run hello-world ls -> displays error because there is no support command like ls to run in the container for hello-world image
* docker ps -> display all running containers
* Life cycle of containers : docker run = docker create(Make File System ready) + docker start(getting to run) 
* docker ps --all - Displays all existed and running containers
* docker start -a imageId - we can run which are existed
* docker system prune - Remove all stopped/unused containers 
* docker logs containerId - Retrieves logs 
* docker kill containerId(Dont get time to cleanup or save file) or docker stop containerId(get time to cleanup or save file) - to stop the running container
* docker exec -it containerId command - command goes inside the container ex : docker exec -it rediscontainerId redis-cli
* docker build . - Build the image from Dockerfile
* docker build -t XYZ/redis:latest . - Build the image with XYZ/redis:latest
* docker commit -c 'CMD ["redis-server"]' -> Manually we can add for the image
* docker run -p 8080:8080 imageId -> Port Mapping from Local port 8080 to ContainerPort - 8080 