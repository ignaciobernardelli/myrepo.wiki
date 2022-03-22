### Basic Commands

`docker pull <image-name>` = pull docker image

`docker run <container-name>` = run container with image

`docker run -dp 3000:3000 <image-name>` = run container with image and nat the specific port with localhost

`docker ps` = view containers running

`docker ps -a` = view all containers no matter its state

`docker images` = view downloaded images

`docker start <container-ID>` = start specific container

`docker logs <container-ID>` = view container logs

`docker logs -f <container-ID>` = logs in real-time

`docker exec -it <container-ID> sh` = execute command into container running (-i: interactive session, -t: terminal emmulated, sh: shell)

`docker stop <container-ID>` = stop container

`docker run -d <image-name>` = run in background for example nginx (`docker run -d nginx`)

`docker run -v <dir-location-local>:<dir-location-container> <image-name>` = configure a persisten volume

`docker login` = sign in hub.docker.com

`docker-compose up -d` = Up configuration docker compose file

`docker-compose down` = down configuration from docker-compose file


