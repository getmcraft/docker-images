# GetMCraft Docker images

One GitHub Actions workflow that builds six small Minecraft tools from their GitLab source and pushes them to Docker Hub.

| Image | What it does |
| --- | --- |
| [minecraft-server-status](https://hub.docker.com/r/getmcraft/minecraft-server-status) | version and player count of a Java server |
| [minecraft-version-decoder](https://hub.docker.com/r/getmcraft/minecraft-version-decoder) | explains version numbers such as 26.2 |
| [slime-chunk-finder](https://hub.docker.com/r/getmcraft/slime-chunk-finder) | slime chunks for a Java seed |
| [nether-portal-calculator](https://hub.docker.com/r/getmcraft/nether-portal-calculator) | web page for linking portals |
| [minecraft-world-backup](https://hub.docker.com/r/getmcraft/minecraft-world-backup) | backs up a world folder |
| [minecraft-xp-calculator](https://hub.docker.com/r/getmcraft/minecraft-xp-calculator) | points for each XP level |

## How it works

The workflow starts only by hand from the Actions tab. It needs one repository secret, DOCKERHUB_TOKEN, with read and write access to Docker Hub.

The source code is on [GitLab](https://gitlab.com/getmcraft).

## About

Maintained by [GetMCraft, a website that follows new Minecraft updates and versions](https://getmcraft.com/). Not affiliated with Mojang or Microsoft.
