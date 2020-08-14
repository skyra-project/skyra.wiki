[![](./assets/logos/redis.png)](https://redis.io/)

**Table of contents**

-   [What is Saelem?](#what-is-saelem)
-   [Why do we use Saelem?](#why-do-we-use-saelem)
-   [Setting up Saelem](#setting-up-saelem)
    -   [Prerequisites](#prerequisites)
    -   [Starting your Saelem instance](#starting-your-saelem-instance)
        -   [Setitng up the environment](#setitng-up-the-environment)
        -   [Starting the Docker container](#starting-the-docker-container)

# What is Redis?

Redis is an open source (BSD licensed), in-memory data structure store, used as a database and cache for [Saelem].

# Setting up Redis

## Prerequisites

You will need to install [Docker] if you want to easily create and manage the PostgreSQL instance. You should also be sure to install [docker-compose] to make the process easiest.

Next we recommend you install [PowerShell Core] as we provide a PowerShell script to call various [docker-compose] commands. This is optional however, if you know your way around [docker-compose] or have an extension such as [Docker for VSCode][].

Lastly in order to use Saelem you will also need to setup [Redis]. Please refer to the [Redis page][]

## Starting your Redis instance

### Setitng up the environment

1. Copy the [`redis.conf`] file in the [`configs`] directory and rename the new file to [`redis.local.conf`]
1. Fill in the password as desired. This should match the values in [`.env.local`]  
    Note: **_DO NOT edit the port!_**

### Starting the Docker container

Start a Redis container:

```ps1
# When using Powershell
yarn dockerps start redis

# When not using Powershell
docker-compose -p skyra -f ./docker/docker-compose.yml up -d redis
```

[astrology.tv]: https://astrology.tv
[docker]: https://docs.docker.com/desktop/
[docker-compose]: https://docs.docker.com/compose/install/
[powershell core]: https://github.com/PowerShell/PowerShell#get-powershell
[docker for vscode]: https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
[redis]: https://redis.io
[saelem]: ./Saelem
[redis page]: ./Redis
[`.env.local`]: ./../blob/main/docker/configs/.env.local
[`configs`]: ./../blob/main/docker/configs/
[`redis.conf`]: ./../blob/main/docker/configs/redis.conf
[`redis.local.conf`]: ./../blob/main/docker/configs/redis.local.conf
