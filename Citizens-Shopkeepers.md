There is **experimental support** for shopkeepers using Citizens NPCs as object type (disabled by default, see the [[Configuration]]). This feature requires the plugin [Citizens](https://www.spigotmc.org/resources/citizens.13811/).

This allows using shop entities which the Shopkeepers plugin doesn't support by itself, because doing so would drastically increase the work for maintaining the plugin. Examples are player NPCs and various mob types. Also Citizens NPCs come with additional features like custom behavior (talking, walking, etc.).

The permission needed to create citizens shops is `shopkeeper.citizen`.

You can create an admin citizens shopkeeper with the command `/shopkeeper npc`.  
Alternatively, there is a `'shopkeeper'` trait which you can assign to already existing citizens NPCs, however, creating the citizens with the above command is the recommended way of doing it.

Citizens admin shopkeepers will default to normal villagers as mob type. You will have to use the citizens commands to change the mob type of the NPC.

Citizens player shopkeepers will automatically default to player-type NPCs with the name of the shop owner. There is a [[configuration option|Configuration]] which determines if players are allowed to rename those NPC player shops (default: `false`).