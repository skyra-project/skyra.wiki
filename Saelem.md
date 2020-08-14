[![](./assets/logos/saelem.png)](https://github.com/skyra-project/saelem/)

**Table of contents**

-   [What is Saelem?](#what-is-saelem)
-   [Why do we use Saelem?](#why-do-we-use-saelem)
-   [Setting up Saelem](#setting-up-saelem)
    -   [Prerequisites](#prerequisites)
    -   [Starting your Saelem instance](#starting-your-saelem-instance)
        -   [Setitng up the environment](#setitng-up-the-environment)
        -   [Starting the Docker container](#starting-the-docker-container)

# What is Saelem?

Saelem is a horoscope API for Skyra that utilizes [astrology.tv] to present horoscope information.

# Why do we use Saelem?

There simply aren't any good public horoscope API's out there. Either they lack data, often crash, return inconsistent data, are considered inaccurate to horoscope lovers, or are paid. So instead we decided to make our own.

# Setting up Saelem

## Prerequisites

You will need to install [Docker] if you want to easily create the Saelem instance. You should also be sure to install [docker-compose] to make the process easiest.

Next we recommend you install [PowerShell Core] as we provide a PowerShell script to call various [docker-compose] commands. This is optional however, if you know your way around [docker-compose] or have an extension such as [Docker for VSCode][].

Lastly in order to use Saelem you will also need to setup [Redis]. Please refer to the [Redis page][]

## Starting your Saelem instance

### Setitng up the environment

1. Copy the [`.env`] file in [`configs`] directory and rename the copy to [`.env.local`]
1. Fill in `SAELEM_REDIS_PASSWORD` as desired. This should match the values in [`redis.local.conf`]
1. Fill in `SAELEM_REDIS_HOST` as desired. The default of `host.docker.internal` works on Windows and MacOs, for Linux use `172.17.0.1`
1. Fill in `SAELEM_REDIS_DATABASE` as desired, this should be a number between 0 and 16.  
   Note: **_DO NOT edit the SAELEM_REDIS_PORT_**

### Starting the Docker container

Start a Saelem container:

```ps1
# When using Powershell
yarn dockerps start saelem

# When not using Powershell
docker-compose -p skyra -f ./docker/docker-compose.yml up -d saelem
```

[astrology.tv]: https://astrology.tv
[docker]: https://docs.docker.com/desktop/
[docker-compose]: https://docs.docker.com/compose/install/
[powershell core]: https://github.com/PowerShell/PowerShell#get-powershell
[docker for vscode]: https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
[redis]: https://redis.io
[redis page]: ./Redis
[`.env.local`]: ./../blob/main/docker/configs/.env.local
[`.env`]: ./../blob/main/docker/configs/.env
[`configs`]: ./../blob/main/docker/configs/
[`redis.local.conf`]: ./../blob/main/docker/configs/redis.local.conf
