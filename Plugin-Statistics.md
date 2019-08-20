![Plugin usage statistics](https://bstats.org/signatures/bukkit/Shopkeepers.svg)

This plugin uses [bStats](https://bstats.org/plugin/bukkit/Shopkeepers/) to collect **anonymous** statistics, which helps determining how many servers are using the plugin, which minecraft versions it is used with the most, and to which degree the different features are used.

Here is a list of all currently tracked information:

* Common information: The number of servers using the plugin, the number of players on these servers, online mode, minecraft version, plugin version, core count, system arch, operating system, server country, java version.
* Shopkeepers specific information: Usage of various related plugins (Citizens, Towny, WorldGuard, Gringotts, other Vault economy plugins), number of shops, whether player shops are used, whether certain features are enabled in the config (ex. world-guard/towny compatibility, citizens shops, instant saving, colored names, chest protection, removal of inactive shops, tax rate, strict item comparison, purchase logging, disabling of other villagers, ..), the number of worlds containing shops.

All information can be publicly viewed here: https://bstats.org/plugin/bukkit/Shopkeepers/

You can disable bStats for all plugins on your server by editing the file `plugins/bStats/config.yml`, or alternatively disable it only for Shopkeepers by setting `enable-metrics` to `false` inside Shopkeepers' config.
