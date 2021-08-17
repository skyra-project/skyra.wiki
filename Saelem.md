[![](./assets/logos/saelem.png)](https://github.com/skyra-project/saelem/)

**Table of contents**

-   [What is Saelem?](#what-is-saelem)
-   [Why do we use Saelem?](#why-do-we-use-saelem)
-   [Setting up Saelem](#setting-up-saelem)
    -   [Prerequisites](#prerequisites)
    -   [Starting your Saelem instance](#starting-your-saelem-instance)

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

Start a Saelem container:

```ps1
# When using Powershell
yarn dockerps start saelem

# When not using Powershell
docker-compose -p skyra -f ./.docker/docker-compose.yml up -d saelem
```

[astrology.tv]: https://astrology.tv
[docker]: https://docs.docker.com/desktop/
[docker-compose]: https://docs.docker.com/compose/install/
[powershell core]: https://github.com/PowerShell/PowerShell#get-powershell
[docker for vscode]: https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker
[redis]: https://redis.io
[redis page]: ./Redis
