It is possible to create items that execute a command when they are traded, instead of being given to the trading player or shopkeeper.

## Create an item that executes a command when traded

You can use the [`/shopkeeper setTradedCommand <command|'-'|'?'>`](https://github.com/Shopkeepers/Shopkeepers-Wiki/wiki/Commands/) command to assign a command to the item that you currently hold in your main hand.  
Examples:
- `/shopkeeper settradedcommand tellraw {player_name} "Items received. Thank you."`
- `/shopkeeper settradedcommand eco give {player_name} 100`

When the item is traded (either sold by or to a shopkeeper), it is destroyed and the assigned command is executed as often as there are items in the traded item stack.

The command is stored inside the item's data in the `PublicBukkitValues` section with key `shopkeepers:traded_command`.  
You can use other tools, commands, or plugins to change the appearance and other properties of the item however you like: As long as the item contains a value with this key, it will execute the command when it is traded.

## Placeholders

The following placeholders are supported inside the assigned command:
- `{player_name}`: Replaced with the trading player's name.
- `{player_uuid}`: Replaced with the trading player's unique id.
- `{player_displayname}`: Replaced with the trading player's display name.
- `{shop_uuid}`: Replaced with the shopkeeper's unique id.

## Trading for nothing in return

This feature can also be used to set up trades that give nothing in return, e.g. if you, as an admin, want to use a player shopkeeper as a sophisticated way to collect items: Just set up a trade with a result item that has some dummy command (e.g. `tellraw`) assigned.

## Limitations

This feature is not meant to replace the requirement for custom third-party plugins or scripts in order to implement complex or custom behaviors. In order to reduce implementation and maintenance effort and prevent this feature from evolving into a complex scripting engine over time, only a single command can be assigned to an item, and only a very limited set of placeholders is supported (see above).

Any more advanced features are left to be implemented by third-party plugins or scripts, and then for example be invoked via command.

If additional context information is required, e.g. about the shopkeeper's location or shop owner, a custom plugin that listens for the `ShopkeeperTradeEvent` might be better suited to implement the intended behavior.

## Executing multiple commands

Simple command sequences can be defined via command aliases in Bukkit's [`commands.yml`](https://bukkit.fandom.com/wiki/Commands.yml) file.

## Executing the command as the trading player

The assigned command is run by the server console.  
You can use Minecraft's [`/execute`](https://minecraft.fandom.com/wiki/Commands/execute) command to execute a command as the trading player.


## Other advanced features

For more advanced features, e.g. random command selections, conditional commands, delays between commands, etc., you need to find a third-party plugin that implements this feature and that can be invoked via a single command.

Alternatively, you can also take a look at scripting plugins such as [`DenizenScript`](https://denizenscript.com/): This plugin allows you to write custom scripts that can then be invoked via their [`/ex`](https://meta.denizenscript.com/Docs/Languages#/ex%20command) command.


