* Have a redis server running, preferably on docker : `docker pull redis`
* Run the docker image of redis by : `docker run -d -p 6379:6379 redis`
* DO NOT `kill` the docker container. Do `docker stop`, remember the container name and then `docker restart container_name`