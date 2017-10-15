An always up-to-date list of all **static** permission nodes, their defaults and their child-permissions can also be found in the [[plugin.yml|https://github.com/blablubbabc/Shopkeepers/blob/master/src/main/resources/plugin.yml]] of the plugin.

Permission | Default | Description
--- | --- | ---
`shopkeeper.*` | op | Includes all other permissions.
`shopkeeper.debug` | op | Access to the debug command.
`shopkeeper.bypass` | op | Allows bypassing certain restrictions. Modify and transfer player's shops you do not own.
`shopkeeper.reload` | op | Access to the reload command.
`shopkeeper.list.own` | everyone | List the own player shops via command.
`shopkeeper.list.others` | op | List the shops of other players via command.
`shopkeeper.list.admin` | op | List all admin shops via command.
`shopkeeper.remove.own` | op | Remove the own player shops via command.
`shopkeeper.remove.others` | op | Remove the shops of other players via command.
`shopkeeper.remove.all` | op | Remove all players shops of all players at once via command.
`shopkeeper.remove.admin` | op | Remove all admin shops via command.
`shopkeeper.remote` | op | Remotely open admin shops via command.
`shopkeeper.transfer` | op | Transfer player shops to another player.
`shopkeeper.settradeperm` | op | Set the trade permissions for admin shopkeepers.
`shopkeeper.setforhire` | op | Set a shopkeeper to be up for hire.
`shopkeeper.hire` | everyone | Allows hiring of shopkeepers.
`shopkeeper.help` | everyone | Access to the help command.
`shopkeeper.trade` | everyone | Allows trading with shopkeepers.
`shopkeeper.admin` | op | Create and modify admin shops.
`shopkeeper.player` | none | Create any type of player shop.
`shopkeeper.player.normal` | everyone | Create normal player shops.
`shopkeeper.player.book` | everyone | Create book-selling player shops.
`shopkeeper.player.buy` | everyone | Create buying player shops.
`shopkeeper.player.trade` | everyone | Create item trading player shops.
`shopkeeper.entity.<mob-type>` | none | Create shopkeepers of the specified mob type.
`shopkeeper.entity.*` | op | Create shopkeepers of all mob types.
`shopkeeper.entity.villager` | everyone | Create villager shopkeepers.
`shopkeeper.entity.witch` | everyone | Create witch shopkeepers.
`shopkeeper.entity.creeper` | everyone | Create creeper shopkeepers.
`shopkeeper.sign` | everyone | Create sign shopkeepers.
`shopkeeper.citizen` | op | Create citizen (npc) shopkeepers.
`shopkeeper.maxshops.<count>` | none | Specifies the maximum number of player shops a player can have. Only values configured in the config can be used.

