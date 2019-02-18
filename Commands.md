Usually commands are not needed to create or setup shops. Most of the listed commands are therefore only useful for admins. Information about the required permission node for each command can be found at the [[Permissions]] page.

### Help

Using the **/shopkeepers help** command will display the available commands. Commands for which a player doesn't have the needed permission get filtered out.

### Create shopkeeper via command

Admin shopkeepers can be created by using **/shopkeepers [shop type] [object type]** while looking at a block. Player shopkeepers can be created via this same command if the player targets a chest, and creating player shops via command is enabled in the config.

### Reload

You can use the **/shopkeepers reload** command to reload the plugin. This will save any changes and reload the config file.

### Debug

Use **/shopkeepers debug** to toggle debug mode. This allows you to see sometimes useful information in the console.
Also there is a **/shopkeepers checkitem** command, which prints debug information about the item in hand, and the item in the next slot.  
And there is a **/shopkeepers check** command that prints useful statistics about the amount of loaded chunks, loaded shopkeepers and time spent for AI and gravity processing.

### List

Use **/shopkeeper list [player|'admin'] [page]** to list the players own shops (if no player / 'admin' is specified), the shops of a specified player or all admin shops. The shops are divided into pages.

### Remove

Use **/shopkeeper remove [player|'all'|'admin']** to remove the players own shops (if no player/'admin' is specified), the shops of a specified player, all player shops, or all admin shops. The command needs to be confirmed by the player via **/shopkeeper confirm**.

### Give

**/shopkeepers give \[player] \[amount]** gives the specified player shop creation items.

### Remote

**/shopkeepers remote \<shopName>** allows opening of **admin** shopkeepers remotely by referencing them by their name, id or unique id.

### Edit

**/shopkeepers edit \[shopName]** allows editing shopkeepers remotely by targeting them, or by referencing them by their name, id or unique id.

### Transfer

Use **/shopkeepers transfer \<newOwner>** to transfer ownership of a shopkeeper to another player. You must use this command while looking at a shopkeeper or the chest owned by a shopkeeper.

### Trading permission

Use **/shopkeepers setTradePerm \<shop-id> \<tradePerm|-|?>** to set, remove (-) or display (?) the trading permission for an admin shopkeeper specified by id, unique id, or name. This trading permission will be required when a player tries to trade with the affected shopkeeper, additionally to the general trade permission.

### Hire

Use **/shopkeepers setforhire** to set a player shopkeeper for hire. Hold the hire cost in your hand and look at a shopkeeper or chest owned by a shopkeeper when you use this command. This will allow another player to pay the hire cost and gain ownership of that shopkeeper.