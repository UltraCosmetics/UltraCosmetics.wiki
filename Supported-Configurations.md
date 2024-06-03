## Supported Server Software
Any Spigot-based server software should run UC. [Paper](https://papermc.io/downloads/paper) is highly recommended.

Any "Forge with Bukkit merging software" like Mohist may work with UC, but you will likely experience some issues that cannot be fixed in UC itself.

## Supported Minecraft Versions

If you're looking to properly run UC on a specific MC version, this table will tell you the latest version of UC you can use on that MC version. If your MC version does not run on the **Latest** UC, it's highly recommended that you update your server, so you can have the latest UC fixes and features.

| MC version | UC version |
| ---------- | ---------- |
| 1.17.1 - latest (except 1.19.0) | **[Latest](https://www.spigotmc.org/resources/10905/)** |
| 1.19.0 | [2.7](https://www.spigotmc.org/resources/10905/download?version=455012) |
| 1.8.8 - 1.16.5 | [3.5](https://www.spigotmc.org/resources/10905/download?version=541683) |

## Available features

The set of UC features available to you depends on what version of UC you're using and what Minecraft version you're running.

| Feature | Minecraft version | Last UC version to support |
| ------- | ----------------- | -------------------------- |
| Pets | 1.8.8 - 1.12.2 | [2.9.4](https://www.spigotmc.org/resources/10905/download?version=482629) |
| Pets | 1.13 - 1.16.5 | [3.5](https://www.spigotmc.org/resources/10905/download?version=541683) |
| Pets | 1.17.1 - latest | [**Latest**](https://www.spigotmc.org/resources/10905/) |
| Slime/spider mounts | \<various\> | \<various\> |
| Slime/spider mounts | 1.19.4 + 1.20.4 | [**Latest**](https://www.spigotmc.org/resources/10905/) |

## Supported Databases

| Database | MC 1.12.2 and under | MC 1.13+ |
| -------- | ------------------- | -------- |
| MariaDB 10+ | Yes | Yes |
| MySQL Server 5.7 | Yes | Yes |
| MySQL Server 8+ | **NO**<sup>1</sup> | Yes |
| Other | **?** | **?** |

<sup>1</sup> This is a limitation of the outdated SQL driver included with Spigot (and derivatives) at this version. In order to fix this, UC would have to include its own SQL driver, which is unlikely to happen for such a niche configuration.