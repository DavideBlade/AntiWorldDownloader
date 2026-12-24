<div align="center">

# AntiWorldDownloader

**Prevent stealing of your maps!**

[![SpigotMC](https://img.shields.io/badge/SpigotMC-download-b01818?style=flat&logo=spigotmc&logoColor=white)](https://www.spigotmc.org/resources/antiworlddownloader.99356/)
[![Hangar](https://img.shields.io/badge/Hangar-Velocity-b01818?style=flat)](https://hangar.papermc.io/DavideBlade/AntiWorldDownloader)
[![Build](https://github.com/DavideBlade/AntiWorldDownloader/actions/workflows/build.yml/badge.svg)](https://github.com/DavideBlade/AntiWorldDownloader/actions/workflows/build.yml)

<img width="560" src="https://i.imgur.com/JPoQi3a.png" alt="Disconnect screen with the text: WorldDownloader is forbidden here!">

</div>

When a player joins with the World Downloader mod, the mod announces itself to the server on its own plugin channel (`WDL|INIT` up to 1.12, `wdl:init` since 1.13). The plugin listens there and runs a command of your choice, by default a kick.

> [!NOTE]
> World Downloader can't always be detected. Many world downloaders leave no trace, and no plugin can block those.

## Setup

There is one `AWD.jar` for all three platforms. Put it on the server or proxy where the mod should be blocked.

| Platform | API versions it is compiled against |
|---|---|
| Spigot | 1.8 to 26.4 |
| BungeeCord | 1.8 to 26.1 |
| Velocity | 3.3 to 4.4 |

## Configuration

```yaml
# Language of messages: bn, cn, de, en, es, fr, it, pl or ru
Locale: en
# %player is the player name, & starts a color code
Command: 'kick %player &4&lWorldDownloader is forbidden here!'
# Tell the console who tried to join with World Downloader
Debug: true
```

`Command` is run by the console, so a ban or a message to your staff works as well.

| Command | What it does |
|---|---|
| `/awd` | Plugin information |
| `/awd help` | List of commands |

Players with the permission `antiwdl.allow` may join with World Downloader. Operators have it by default.

## Building

```
mvn verify
```

The jar for all platforms is `dist/target/AWD.jar`.

<div align="center">
<br>
<sub><a href="https://www.spigotmc.org/resources/antiworlddownloader.99356/">SpigotMC</a> | <a href="https://hangar.papermc.io/DavideBlade/AntiWorldDownloader">Hangar (Velocity)</a> | <a href="https://github.com/DavideBlade/AntiWorldDownloader/issues">Issues</a> | <a href="LICENSE.md">License</a></sub>
</div>
