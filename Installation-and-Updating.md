## Installation

1. Download the latest release version of Shopkeepers here: https://dev.bukkit.org/projects/shopkeepers/files  
   Each file should mention the bukkit / minecraft versions it supports.

2. Make sure that you are running the latest version of a supported bukkit / spigot server. You can find more information on server setup here: https://www.spigotmc.org/wiki/spigot/

3. Stop your server.

4. Drop the downloaded Shopkeepers.jar into your server's plugins folder.

5. Start your server

6. Check your server log for issues, verify that everything works.

## Updating

Most updates to newer versions of Shopkeepers can be done by simply stopping the server, exchanging the Shopkeepers.jar and starting the server again.  
However, to prevent issues you should always follow these steps nevertheless:

1. Read the **changelogs** for **all** updates since your currently installed version. Sometimes those contain notes about potential issues and migration instructions. If you are updating from a very old version, you might even have to first update to a version in-between in case the latest version does no longer support migration from your currently installed version.

2. **Backup** the shopkeeper plugin folder prior to updating to prevent data loss.

3. Sometimes the default config settings get changed, new settings get added or previous settings get removed. Check the changelogs for any **config migrations** you might have to manually perform. If you run into issues it might make sense to remove your config file, let the plugin regenertate the default one on the next start, and then reapply your changes to the default config.

## Directory structure

Shopkeepers will create its base directory inside the server's plugins folder at: `<serverDirectory>/plugins/Shopkeepers/`

The whole directory structure looks like this:

```ruby
../plugins/ # The server's plugins folder
    +--Shopkeepers/ # Base directory for the plugin
        |-- config.yml # The configuration and messages
        |-- save.yml # The saved shopkeeper data (shops, trades, ..)
        |-- # additional language files (optional)
```