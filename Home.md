![...](http://www.spigotmc.org/data/attachments/26/26040-0b867f7e4628c3163e4c50d8b61427bb.jpg)

## Oglofus Protection [![Build Status](https://travis-ci.org/nikosgram13/OglofusProtection.svg)](https://travis-ci.org/nikosgram13/OglofusProtection)

Oglofus Protection allows a player to place a special block, and this protects their area from griefing, like PreciousStones!

See the Configuration Page if you would like to change the block types, the dimensions, set group limiting, etc.

When the player places the block it creates a WorldGuard Region that gives the player ownership of that area and in turn grief protection. If the player breaks the ProtectionBlock then they get the stone back and the region is removed from WorldGuard's Region List.

### Configuration:
Check out the configuration file: [https://github.com/nikosgram13/OglofusProtection/wiki/Configuration](https://github.com/nikosgram13/OglofusProtection/wiki/Configuration)

### Commands:
Check out the command list: [https://github.com/nikosgram13/OglofusProtection/wiki/Commands](https://github.com/nikosgram13/OglofusProtection/wiki/Commands)

### Permissions:
Check out the permission list: [https://github.com/nikosgram13/OglofusProtection/wiki/Permissions](https://github.com/nikosgram13/OglofusProtection/wiki/Permissions)

### Requirements:
* [Java 7](http://java.com/en/download/manual.jsp)
* [Spigot v1.8+](https://hub.spigotmc.org/jenkins/job/BuildTools/lastBuild/)
* Oglofus Protection requires a version of the Minecraft server that supports the Bukkit API, which includes Spigot. The official Minecraft server is not supported.
* [WorldEdit](http://www.enginehub.org/worldedit) is used to create static commands, otherwise Oglofus Protection won't do anything (set not to load if WorldEdit isn't found).
* [WorldGuard](http://www.enginehub.org/worldguard) is used to create and remove regions when the blocks are placed, otherwise Oglofus Protection won't do anything (set not to load if WorldGuard isn't found).

### Download:
Download the latest version from: 
* [GitHub](https://github.com/nikosgram13/OglofusProtection/releases/)
* [BukkitDev](http://dev.bukkit.org/bukkit-plugins/oglofusprotection/)
* [Spigot](http://www.spigotmc.org/resources/oglofus-protection.4873/)

### Installation:
1. If you downloaded Oglofus Protection as a ZIP file, extract it to find “OglofusProtection-version.jar” inside. Otherwise, you should already have a .jar file.
2. In your server folder, create a “plugins” folder if one does not yet exist.
3. Copy the OglofusProtection-version.jar file into the plugins folder.
4. Start your server.

## Servers:
- play.hackypixelz.net
- play.piggy-craft.eu

> Check your server log for errors. If you encounter errors, see the troubleshooting page.