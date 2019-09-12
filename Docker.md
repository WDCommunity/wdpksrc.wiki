Docker allows you to run almost anything on your My Cloud NAS. Usually you'll use it over the command line, but for basic usage you may get around with the Portainer web app.

## Tutorial

TODO.

## How it works on OS3
OS3 ships with an old version of Docker. The package on wdcommunity.com disables the old docker and links to the new binaries instead.

### Docker root
The docker root is located at `/shares/Volume_1/Nas_Prog/_docker`, symlinked at `/var/lib/docker`.
 Any data from docker specific containers can be found here.

For ARM based installations we made a custom build that doesn't depend on the `seccomp` kernel module.

## Uninstall
When you want to completely erase the changes made by this package, uninstall docker via the apps tab in the web UI.
Then use SSH (e.g. with winscp) to remove the [docker root](#Docker root).

## Portainer
The Docker package here ships with "Portainer", a web service to manage your Docker server.

To update Portainer, see [here](https://github.com/WDCommunity/wdpksrc/issues/41).

## Docker swarm

Requires extra kernel module. See wd community forum.