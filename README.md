# sbox-linux-server-docker
Dockerized s&box linux dedicated server.

## Usage
```
# Build Docker Image
docker build -t tsktp/sbox-linux-server-docker:latest .

# Latest Public Build
docker run -e SERVER_GAME_ARG="facepunch.walker garry.scenemap" -e SERVER_HOSTNAME_ARG="My Dedicated Server" -e SERVER_MOTD_ARG="Hello World!" ghcr.io/tsktp/sbox-linux-server-docker:latest

# Staging Build
docker run -e SERVER_GAME_ARG="facepunch.walker garry.scenemap" -e SERVER_HOSTNAME_ARG="My Dedicated Server" -e SERVER_MOTD_ARG="Hello World!" ghcr.io/tsktp/sbox-linux-server-docker:staging

# Interactive
docker run --rm -it --entrypoint bash tsktp/sbox-linux-server-docker:latest
```