DOCKER COMPOSE 
* SEPERATE CLI that gets installed with docker
* Used to Start multiple docker containers at the same time
* automates some long docker run arguments which we are passing
* docker-compose.yml 

`version: "3"`
`services:`
   `redis-server:`
       `image: 'redis'`
   `node-app:`
       `build: .`
       `ports:`
        `- : "8080":"8080"`

* docker-compose up - runs all the containers mentioned in the docker-compose.yml file
* docker-compose up --build - build and run all the containers
* docker-compose up -d - runs in the background
* docker-compose down - stop all the containers

