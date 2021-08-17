[![](./assets/logos/redis.png)](https://redis.io/)

**Table of contents**

-   [What is Redis?](#what-is-redis)
-   [Setting up Redis](#setting-up-redis)
    -   [Prerequisites](#prerequisites)
    -   [Starting your Redis instance](#starting-your-redis-instance)

# What is Redis?

Redis is an open source (BSD licensed), in-memory data structure store, used as a cache for [Saelem].

# Setting up Redis

## Prerequisites

You will need to install [Docker] if you want to easily create the Redis instance. You should also be sure to install [docker-compose] to make the process easiest.

Next we recommend you install [PowerShell Core] as we provide a PowerShell script to call various [docker-compose] commands. This is optional however, if you know your way around [docker-compose] or have an extension such as [Docker for VSCode][].

## Starting your Redis instance

Start a Redis container:

```ps1
# When using Powershell
yarn dockerps start redis

# When not using Powershell
docker-compose -p skyra -f ./.docker/docker-compose.yml up -d redis
```

[docker]: https://docs.docker.com/desktop/
[docker-compose]: https://docs.docker.com/compose/install/
[powershell core]: https://github.com/PowerShell/PowerShell#get-powershell
[docker for vscode]: https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
[redis]: https://redis.io
[saelem]: ./Saelem
