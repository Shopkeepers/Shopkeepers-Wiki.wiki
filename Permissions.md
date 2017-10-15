## Permissions

An always up-to-date list of all **static** permission nodes, their defaults and their child-permissions can also be found in the [[plugin.yml|https://github.com/blablubbabc/Shopkeepers/blob/master/src/main/resources/plugin.yml]] of the plugin.

Permission &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Default | Description
--- | --- | ---
shopkeeper.* | op-only | Includes all other permissions.
shopkeeper.debug | op-only | Access to the debug command.
shopkeeper.bypass | op-only | Allows bypassing certain restrictions. Modify and transfer player's shops you do not own.
shopkeeper.reload | op-only | Access to the reload command.
shopkeeper.list.own | everyone | List the own player shops via command.
shopkeeper.list.others | op-only | List the shops of other players via command.
shopkeeper.list.admin | op-only | List all admin shops via command.
shopkeeper.remove.own | op-only | Remove the own player shops via command.
shopkeeper.remove.others | op-only | Remove the shops of other players via command.
shopkeeper.remove.all | op-only | Remove all players shops of all players at once via command.
shopkeeper.remove.admin | op-only | Remove all admin shops via command.
shopkeeper.remote | op-only | Remotely open admin shops via command.
shopkeeper.transfer | op-only | Transfer player shops to another player.
shopkeeper.settradeperm | op-only | Set the trade permissions for admin shopkeepers.
shopkeeper.setforhire | op-only | Set a shopkeeper to be up for hire.
shopkeeper.hire | everyone | Allows hiring of shopkeepers.
shopkeeper.help | everyone | Access to the help command.
shopkeeper.trade | everyone | Allows trading with shopkeepers.
shopkeeper.admin | op-only | Create and modify admin shops.
shopkeeper.player | none | Create any type of player shop.
shopkeeper.player.normal | everyone | Create normal player shops.
shopkeeper.player.book | everyone | Create book-selling player shops.
shopkeeper.player.buy | everyone | Create buying player shops.
shopkeeper.player.trade | everyone | Create item trading player shops.
shopkeeper.entity.\<mobtype\> | none | Create shopkeepers of the specified mob type.
shopkeeper.entity.* | op-only | Create shopkeepers of all mob types.
shopkeeper.entity.villager | everyone | Create villager shopkeepers.
shopkeeper.entity.witch | everyone | Create witch shopkeepers.
shopkeeper.entity.creeper | everyone | Create creeper shopkeepers.
shopkeeper.sign | everyone | Create sign shopkeepers.
shopkeeper.citizen | op-only | Create citizen (npc) shopkeepers.
shopkeeper.maxshops.\<option\> | none | Specifies the maximum number of player shops a player can have. Only values configured in the config can be used.

