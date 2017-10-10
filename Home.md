[[images/logos/shopkeepers_logo_small_with_text.png]]

## Welcome to the Shopkeepers wiki!

### About

Shopkeepers is a bukkit plugin for creating custom villager shops.

***

### Installation

1. Download the latest release version of Shopkeepers here: https://dev.bukkit.org/projects/shopkeepers/files  
   Each file should mention the bukkit / minecraft versions it supports.

2. Make sure that you are running the latest version of a supported bukkit / spigot server. You can find more information on server setup here: https://www.spigotmc.org/wiki/spigot/

3. Stop your server.

4. Drop the downloaded Shopkeepers.jar into your server's plugins folder.

5. Start your server

6. Check your server log for issues, verify that everything works.

***

### Updating

Most updates to newer versions of Shopkeepers can be done by simply stopping the server, exchanging the Shopkeepers.jar and starting the server again.  
However, to prevent issues you should always follow these steps nevertheless:

1. Read the changelogs for **all** updates since your currently installed version. Sometimes potential updating issues get noted there.

2. To prevent data loss backup the shopkeeper plugin folder prior to updating.

3. Sometimes the default config settings get changed, new settings added or previous settings removed. Check the changelogs for any manual config updates you might have to perform. If you run into issues it might make sense to remove your config file and let the plugin regenertate the default one on the next start.

***

### Directory structure

Shopkeepers will create its base directory inside the server's plugins folder at: `<serverDirectory>/plugins/Shopkeepers/`

The whole directory structure looks like this:

```ruby
../plugins/ # The server's plugins folder
    +--Shopkeepers/ # Base directory for the plugin
        |-- config.yml # The configuration and messages
        |-- save.yml # The saved shopkeeper data (shops, trades, ..), not meant for manual modification
        |-- # optionally more language files, which can be referenced inside the config
```
