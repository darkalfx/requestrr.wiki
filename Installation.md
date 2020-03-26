# Table of Contents:

- [Unraid](https://github.com/darkalfx/requestrr/wiki/Installation#unraid)
- [Docker](https://github.com/darkalfx/requestrr/wiki/Installation#docker)
- [Linux](https://github.com/darkalfx/requestrr/wiki/Installation#linux)
- [Windows](https://github.com/darkalfx/requestrr/wiki/Installation#windows)
- [macOS](https://github.com/darkalfx/requestrr/wiki/Installation#macos)

## Unraid
Install the [Unraid Communication Applications Plugin](https://forums.unraid.net/topic/38582-plug-in-community-applications/), then inside the plugin search for Requestrr and then click download.

### Updating for Unraid
Unraid should automatically detect that updates are available and present you with an update button to click on.
Some users have reported that sometimes it takes a while for Unraid to realize that's an update, apparently restarting Unraid fixes it.

## Docker
Make sure that you've installed [docker](https://docs.docker.com/install/) on your computer, then install Requestrr via docker by typing the following command:

    docker run --name requestrr \
    -p 4545:4545 \
    -v path to config:/root/config \
    --restart=unless-stopped \
    darkalfx/requestrr

Make sure to replace the **path to config** by the path on your computer where you wish to store Requestrr's configuration, failure to do this will result in a **loss of all settings** whenever you will update Requestrr.

Then open [http://localhost:4545](http://localhost4545) in your browser to access the web portal.

### For Docker-Compose

A docker-compose file is provided [here](https://github.com/darkalfx/requestrr/blob/master/Requestrr.WebApi/docker-compose.yml), make sure to make sure to replace the **path to config** before running the script.

### Updating for Docker

To update Requestrr once it's been installed via docker, type in the following commands: (Might need to add _sudo_ for unix based OSes)

    docker kill requestrr
    docker rm requestrr
    docker pull darkalfx/requestrr

Then run the docker command shown in the docker installation section to re-install Requestrr.

## Linux

Download the latest version of Requestrr [here](https://github.com/darkalfx/requestrr/releases).
Extract the zip file into your target directory then start the bot using `./Requestrr.WebApi`.

Then open [http://localhost:4545](http://localhost:4545) in your browser to access the web portal.

### Updating for Linux

Make sure that you have stopped Requestrr, then download the latest version of Requestrr [here](https://github.com/darkalfx/requestrr/releases) and then extract it over your current installation folder, when it asks if you want to overwrite files, choose to overwrite all files (you will not lose any settings) then start Requestrr again.

## Windows

Download the latest version of Requestrr [here](https://github.com/darkalfx/requestrr/releases).
Extract the zip file into your target directory then run Requestrr.WebApi.exe to start the bot.

Then open [http://localhost:4545](http://localhost:4545) in your browser to access the web portal.

### Updating for Windows

Make sure that you have stopped Requestrr, then download the latest version of Requestrr [here](https://github.com/darkalfx/requestrr/releases) and then extract it over your current installation folder, when it asks if you want to overwrite files, choose to overwrite all files (you will not lose any settings) then start Requestrr again.

## macOS

Download the latest version of Requestrr [here](https://github.com/darkalfx/requestrr/releases).
Extract the zip file into your target directory then start the bot using `./Requestrr.WebApi`.

Then open [http://localhost:4545](http://localhost:4545) in your browser to access the web portal.

### Updating for macOS

Make sure that you have stopped Requestrr, then download the latest version of Requestrr [here](https://github.com/darkalfx/requestrr/releases) and then extract it over your current installation folder, when it asks if you want to overwrite files, choose to overwrite all files (you will not lose any settings) then start Requestrr again.