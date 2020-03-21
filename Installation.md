# Table of Contents:

- [Docker](https://github.com/darkalfx/requestrr/wiki/Installation#docker)
- Linux
- [Windows](https://github.com/darkalfx/requestrr/wiki/Installation#windows)
- macOS

## Docker
Make sure that you've installed [docker](https://docs.docker.com/install/) on your computer, then install Requestrr via docker by typing the following command:

    docker run --name requestrr \
    -p 5060:5060 \
    -v path to config:/root/config \
    --restart=unless-stopped \
    darkalfx/requestrr

Make sure to replace the **path to config** by the path on your computer where you wish to store Requestrr's configuration, failure to do this will result in a **loss of all settings** whenever you will update Requestrr.

### Updating via Docker

To update Requestrr once it's been installed via docker, type in the following commands: (Might need to add _sudo_ for unix based OSes)

    docker kill requestrr
    docker rm requestrr
    docker pull darkalfx/requestrr

Then run the docker command shown [here](https://github.com/darkalfx/requestrr/wiki/Installation#docker) to re-install Requestrr.

## Windows

    Download the latest version of Sonarr from https://sonarr.tv

    Extract the zip file into your target directory. Use a folder that Sonarr process would have write access to (DO NOT use C:\Program Files or C:\Program Files (x86))
    Run NzbDrone.exe once as administrator to register the port and URL with Windows (Required for remote access)1
    Manually start Sonarr by running Nzbdrone.exe or ServiceInstall.exe to install Sonarr as a Windows service.
    Open http://localhost:8989 in your browser

1 The port will be opened on the firewall (if enabled) for the private profile only, if you're connected to a domain or a public network the port will not be opened automatically, but can be done so manually.