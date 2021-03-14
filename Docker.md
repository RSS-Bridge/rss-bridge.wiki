This guide is for people who want to run RSS Bridge using Docker. If you want to run it a simple PHP Webhost environment, see [[Installation]] instead.

## Setup

```bash
docker create \
--name=rss-bridge \
--volume </path/to/whitelist.txt>:/app/whitelist.txt \
--publish 3000:80 \
rssbridge/rss-bridge:latest
```

And access it using `http://IP_Address:3000`. If you'd like to run a specific version, you can run it by:

```bash
docker create \
--name=rss-bridge \
--volume </path/to/whitelist.txt>:/app/whitelist.txt \
--publish 3000:80 \
rssbridge/rss-bridge:$version
```

Where you can get the versions published to Docker Hub at https://hub.docker.com/r/rssbridge/rss-bridge/tags/. The server runs on port 80 internally, and you can publish it on a different port (change 3000 to your choice).

You can run it using a `docker-compose.yml` as well:

```yml
version: '2'
services:
  rss-bridge:
    volumes:
      - ./whitelist.txt:/app/whitelist.txt
    build:
      context: .
    image: rssbridge/rss-bridge:latest
    ports:
      - 3000:80
    restart: unless-stopped
```

You can save this file as `docker-compose.yml`, create a `whitelist.txt` file next to it (just leave the file empty) before running it using `docker-compose up`. Once it gets running, you can edit the `whitelist.txt` [as per the plugins you want to run](Whitelisting).

# Container access and information

|Function|Command|
|----|----|
|Shell access (live container)|`docker exec -it rss-bridge /bin/sh`|
|Realtime container logs|`docker logs -f rss-bridge`|