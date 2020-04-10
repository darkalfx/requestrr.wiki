# Table of Contents:

- [Creating a Webhook for the channel(s)](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#creating-a-webhook-for-the-channels)
- [Downloading the Siri Shortcuts](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#creating-a-webhook-for-the-channels)
- [Configuring the Siri Shortcuts](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#creating-a-webhook-for-the-channels)
- [Using the Siri shortcuts](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#creating-a-webhook-for-the-channels)

## Creating a Webhook for the channel(s)
Open up Discord and find the server with the channel that you want to send the messages via Siri to, then create a webhook to that channel

![editchannel](https://i.imgur.com/g8dF4ZX.png)

Then 

![createwebhook](https://i.imgur.com/7fjAJaS.png)

Then **after saving** copy the webhook URL

![copywebhook](https://i.imgur.com/GThSWwt.png)

### Downloading the Siri Shortcuts
Now go on your Apple device and make sure that the **Allow Untrusted Shortcuts** settings is enabled
(This is found in Settings -> Shortcuts)

![allowuntrustedshortcuts](https://i.imgur.com/LeBy0qr.png)

Then download and install the following shortcuts:

[Click here to download the tv show Siri Shortcut](https://www.icloud.com/shortcuts/bc6febed7d184c0191e077bf740b3fb3)

[Click here to download the movie Siri Shortcut](https://www.icloud.com/shortcuts/c08e5d16e00d4e4c9a4b87a1983ff8fe)

## Configuring the Siri Shortcuts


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

### Auto-Start on Linux

Create a new file called **requestrr.service** inside of **/etc/systemd/system** then copy this content inside of the file:

    [Unit]
    Description=Requestrr Daemon
    After=syslog.target network.target

    [Service]
    User=root
    Group=root
    Type=simple
    WorkingDirectory=/opt/Requestrr/requestrr-linux-x64
    ExecStart=/opt/Requestrr/requestrr-linux-x64/Requestrr.WebApi
    TimeoutStopSec=20
    KillMode=process
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target

Make sure to change the **/opt/Requestrr/requestrr-linux-x64** to wherever you unzipped the requestrr files.

Then open the terminal and execute the following commands

    sudo systemctl enable requestrr.service
    sudo systemctl start requestrr.service

To check the status of the service you can use the following command

    sudo systemctl status requestrr.service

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