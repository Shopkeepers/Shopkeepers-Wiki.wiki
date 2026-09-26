Usually commands are not needed to create or setup shops. Most of the listed commands are therefore only useful for admins. Information about the required permission nodes for each command can be found at the [[Permissions]] page.

## Command Arguments

* `[arg]`: Optional argument. However, some arguments may only be optional in certain cases, such as when running the command as a player, or when looking at a target shopkeeper.
* `<arg>`: Required argument.
* `<arg1|arg2>`: Alternative arguments. Requires input for either argument `arg1` or argument `arg2`.
* `<'label'>`: Literal argument. Requires the actual text `label` as input.
* `[shop]`: Unless noted otherwise, requires you to either look at a shopkeeper, or specify a shopkeeper name, id, or unique id.
* `[player]`: Unless noted otherwise, if no player is explicitly specified, the command affects the executing player.
* `[page]`: Defaults to page `1` when not explicitly specified.

## Commands

#### `/shopkeeper help`

Displays the available commands. Commands for which the player doesn't have the needed permission will be hidden.

#### `/shopkeeper [shop-type] [object-type]`

Creates an admin shopkeeper at the targeted block.  
If creating player shops via command is enabled in the config, and no shop type is specified, and the executing player targets a container block (eg. a chest), this will create a player shopkeeper.

#### `/shopkeeper reload`

Reloads the plugin. This will save any unsaved changes and then reload the config file.

#### `/shopkeeper notify <'trades'>`

Toggles trade notifications on and off during the current game session.

#### `/shopkeeper list [player|'admin'|'all'] [page]`

Lists the player's own shops (if no player nor `'admin'` is specified), the shops of a specified player, or all admin shops. The listing is divided into pages. If player shop expiration is enabled, this also includes information about the remaining time until shop expiration.

#### `/shopkeeper expiration [player]`

List the own / specified player's shopkeepers that are about to expire next.

#### `/shopkeeper history [player|'all'|'self'] [shop=...|owner=...|'own'|'player'|'admin'|'all'] [page]`

Shows the trading history of a player, all players, or yourself with a specific shop, the shops owned by a specific player, your own shops, all player shops, all admin shops or all shops. The listing is divided into pages.

This command is currently only supported when using `trade-log-storage: 'SQLITE'` (see [[Trade-Logging]]). Item metadata (e.g. item display names) can only be retrieved for trades that were logged while using `log-item-metadata: true`.

Example: `/shopkeeper blablubbabc shop=Test` shows the trading history of player "blablubbabc" with the shopkeeper named "Test" (assuming there is only a single shopkeeper with this name).

You can also target a specific shopkeeper via their id, unique id, or by looking at them in-game. However, only the currently existing shopkeepers can be specified by name or id. To look up the trading history of a no longer existing shop, use their unique id.

The player and owner argument also support the look-up of offline players, taking into account the currently existing shop owners and existing online mode players.

Check the permissions: By default, non-op players can only view their own trading history and that of shops owned by them. If the owner of a shop has changed, the previous owner only has access to the trading history from when the shop was still owned by them.

Note: Depending on the trade logging configuration, it can take a few seconds for trades to show up in the trading history.

#### `/shopkeeper remove [shop]`

Removes the specified shopkeeper. You have to either look at the shop to remove, or specify its id, unique id, or name.

The executing player requires editing rights for the target shopkeeper.

It is not possible to remove a hired shopkeeper, unless the executing player has the `shopkeeper.bypass` permission.

#### `/shopkeeper removeAll [player|'player'|'admin']`

Removes the player's own shops (if no argument is specified), the shops of a specified player, all player shops, or all admin shops. The command needs to be confirmed by the player via **`/shopkeeper confirm`**.

It is not possible to remove hired shopkeepers, unless the executing player has the `shopkeeper.bypass` permission.

#### `/shopkeeper give [player] [shop-type] [object-type] [amount]`

Gives the specified player the specified amount of shop creation items.

If `shop-type` or `object-type` is specified, the created shop creation items can only be used to create shopkeepers of the respective type.

`shop-type` only accepts player shop types.

#### `/shopkeeper giveCurrency [player] ['base'|'high'] [amount]`

Gives the specified player the specified amount of currency items which have been defined inside the config.

#### `/shopkeeper setCurrency ['base'|'high']`

Sets the item of the specified currency to the item currently held in hand.

#### `/shopkeeper remote [shop] [player]`

Remotely opens the specified shop. The shop can be identified by name, id, unique id, or by looking at it. Optionally, and if the command executor has the `shopkeeper.remote.otherplayers` permission, the shop can also be opened for another player.

The executing player requires trading rights for the target shopkeeper, even when opening the shop for another player.

#### `/shopkeeper edit [shop]`

Allows editing shopkeepers remotely by targeting them, or by referencing them by their name, id or unique id.

The executing player requires editing rights for the target shopkeeper.

#### `/shopkeeper transfer [shop] <newOwner>`

Transfers ownership of the targeted shopkeeper to another player. If the shop is currently for hire, this also marks the shop as hired, similar as if the new owner has just hired the shop. However, any previous trading offers are preserved.

The executing player requires editing rights for the target shopkeeper.

If the new owner is online, they are informed about the newly acquired shop.

#### `/shopkeeper setTradePerm [shop] <permission|'-'|'?'>`

Sets, removes (`-`), or displays (`?`) the trading permission of an admin shopkeeper. This trading permission will be required additionally to the general trading permission whenever a player tries to trade with the specified shopkeeper.  
You can use any text you want as trading permission. For example, `/shopkeeper setTradePerm Bob my.custom.permission` will require players to have the permission `my.custom.permission` when they try to trade with the shopkeeper named `Bob`.

The executing player requires editing rights for the target shopkeeper.

#### `/shopkeeper setTradedCommand <command|'-'|'?'>`

Sets, removes (`-`), or displays (`?`) the traded command assigned to the item that is currently held in the main hand.  
Example: `/shopkeeper setTradedCommand say Hello world!`

See [Selling Commands](https://github.com/Shopkeepers/Shopkeepers-Wiki/wiki/Selling-Commands).

#### `/shopkeeper setForHire [shop]`

Offers the targeted player shopkeeper for hire. Hold the hiring cost item in your hand and look at a shopkeeper or shop container when you use this command. This allows another player to pay the hiring cost to gain (limited) ownership of that shopkeeper.

The executing player requires editing rights for the target shopkeeper. Primarily meant for admins to set up shopkeepers in a market area that can then be hired by other players.

#### `/shopkeeper setNotForHire [shop]`

Stops offering the targeted player shopkeeper for hire. Look at a shopkeeper or shop container when you use this command.

The executing player requires editing rights for the target shopkeeper.

#### `/shopkeeper teleport [shop] [player] ['force']`

Teleports a player near the specified shopkeeper.

The command tries to find a safe teleport location in a small radius in front of the shopkeeper. The `force` argument can be used to teleport the player even if no safe location is found.

The executing player requires trading rights for the target shopkeeper, even when opening the shop for another player.

#### `/shopkeeper editVillager [villager]`

Opens an editor to edit the specified villager or wandering trader. The villager / wandering trader can either be specified by uuid or by looking at it.

## Shopkeeper Snapshot Commands

#### `/shopkeeper snapshot list [shop] [page]`

Lists the snapshots of a shopkeeper.

The executing player requires editing rights for the target shopkeeper.

#### `/shopkeeper snapshot create [shop] <name>`

Creates a new shopkeeper snapshot with a given name. The name is not allowed to contain color codes or spaces.

The executing player requires editing rights for the target shopkeeper.

#### `/shopkeeper snapshot remove [shop] <name|id>`

Removes a shopkeeper snapshot by name or id.

The executing player requires editing rights for the target shopkeeper.

#### `/shopkeeper snapshot restore [shop] <name|id>`

Restores a shopkeeper snapshot by name or id.

The executing player requires editing rights for the target shopkeeper.


## Debugging and Auxiliary Commands

#### `/shopkeeper confirm`

Players are sometimes prompted to confirm a potentially dangerous action (such as when deleting all shops via command).

#### `/shopkeeper replaceAllWithVanillaVillagers`

Deletes all shopkeepers and replaces them with corresponding vanilla villagers without AI that are configured very similar to villager shopkeepers. This might for example be useful when migrating a world to vanilla Minecraft, e.g. when a server closes a world but wants to provide it as download to its players with all the shopkeepers included.

Mob equipment is not preserved, because vanilla villagers can drop their equipment in certain situations, which might not be intended.

This command requires all of the following permissions: `shopkeeper.debug`, `shopkeeper.remove-all.player`, `shopkeeper.remove-all.admin`

#### `/shopkeeper deleteUnspawnableShopkeepers`

Checks for shopkeepers that previously failed to spawn and optionally deletes them after confirmation.

#### `/shopkeeper cleanupCitizenShopkeepers`

Removes all invalid Citizen shopkeepers. This are for example shopkeepers whose Citizens NPC no longer exists.

#### `/shopkeeper updateItems`

Triggers third-party item updates.

#### `/shopkeeper debug [option]`

Toggles the debug mode or a specific debug option on and off. The debug mode and debug options can also be set inside the config.

With debug mode enabled, the plugin logs additional information to the server console in various situations, which might help with troubleshooting issues.

#### `/shopkeeper check`

Prints statistics about the amount of loaded chunks, entities, loaded shopkeepers and the time spent for AI and gravity processing.

#### `/shopkeeper debugCreateShops [shopCount|'testEquipment']`

Creates shopkeepers for testing purposes.

- Argument `'testEquipment'` is specified: Creates a shopkeeper for each enabled mob type and applies a default equipment. This can be useful to test which equipment slots are supported by the individual mobs. The shopkeepers are spawned in one line, starting at the player's location, in the cardinal direction the player is facing, spaced by 2 blocks. The `shopCount` argument is ignored.
- Otherwise: Creates the specified amount of admin shopkeepers (default: `10`). This can be useful for performance testing. The shopkeepers are spawned in one line, starting at the player's location, in the cardinal direction the player is facing, spaced by 1 blocks.

#### `/shopkeeper checkitem`

Prints debug information about the held items and compares the items in main and off hand.

#### `/shopkeeper yaml`

Prints Bukkit's yaml serialization of the item held in hand, as well as its formatted item data for use inside the config. The output gets also logged to the console for easier copying (and because it is often too large for the in-game chat).

Note: The item's raw Minecraft NBT data can for example be inspected via Minecraft's own [`/data get entity @s` command](https://minecraft.gamepedia.com/Commands/data).

#### `/shopkeeper testDamage [damage] [times-per-tick] [duration-ticks]`

Can be used to debug the performance of handling lots of damage events.

#### `/shopkeeper testKill`

Kills the targeted living entity.

Can be used to simulate other plugins killing shopkeeper mobs directly (bypassing damage events).

#### `/shopkeeper testSpawn [repetitions]`

Measures the time it takes to respawn the active shopkeepers within the current chunk.

