Shopkeepers supports different types of admin and player shops, which differentiate in how their trades are setup, and where they get their supplies from.  
And Shopkeepers supports a wide range of object types, which represent the shop in the world.

## Shop Types

The default available **admin shop types** are: only **admin** currently.  
The default available **player shop types** are: **normal** (alias **sell**), **buy**, **trade**, **book**.  
Each shop type comes with slightly different setup for specifying the trades.

For each shop type there is a permission node a player needs to have in order to create shops of that type. See the [[Permissions Page|Permissions]].

## Object Types

Object types are the things which represent the shop in the world, ex. the villager entity by default.  
The default available object types are: **sign**, **citizen** (alias **npc**), or the **mob name** for all currently supported mob types.

For each object type there is a permission node a player needs to have in order to create shops with that object type. See the [[Permissions Page|Permissions]].  
Additionally, each object type can be globally disabled in the config. See the [[Configuration Page|Configuration]]. Some object types might be disabled by default.

### Available mob types

You can theoretically try to use any mob type as shopkeeper entity. However, not all mob types will actually properly work: While some might only show some weird but harmless behavior, others might cause more serious issues to your server or save-data.

Therefore, only a small tested subset of the available mob types are currently enabled by default.  
If you want to try out (on your own risk) if another mob type works as shopkeeper entity, you will have to manually enable it in the [[config|Configuration]]. You can find a list of all available entity type names in [Spigot's documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) (Note: This list contains the names of all entity types the server knows about, not only living entities / mobs).

Also each of those enabled mob types can only be used if the player has the needed permission node: `shopkeeper.entity.<mobtype>` (or `shopkeeper.entity.*` for access to all enabled mob types). Example: `shopkeeper.entity.villager`  
By default players are only able to create villager, witch or creeper shops (if those are not disabled).

For compatibility with older versions of Shopkeepers there exist alternative permission nodes for some mob types: `shopkeeper.villager`, `shopkeeper.witch` and `shopkeeper.creeper`. Try to avoid these though, in case they are going to be removed in the future.

Every shopkeeper entity's AI will be overwritten so it doesn't wander away and is invulnerable to damage. It will also teleport back to its spawn location after a few seconds if it gets bumped out of place.

If you want to use other entity types you might want to try out Shopkeeper's integration with the Citizens plugin! You can find more information about that [[here|Citizen Shopkeepers]].

## Shop creation

### Admin shops

Admin shops have infinite supplies and can trade any items you want them to trade.

To create an admin shop, just use the command **/shopkeeper [object type]** while looking at a (non-chest) block. A shopkeeper will be spawned at the block you are looking at.

For editing the shop and setting up trades see the [[Shop-Setup section|Creating-Shops#shop-setup]] below.

### Player shops

Player shops pull their supply from a chest.

To create a player shop, you will need a **villager spawn egg** (or whatever item is defined in the config file). Make sure that you are not in creative mode when creating the shop.  
First, you can right-click in air (not on a block) to cycle through the different **shop types** (normal, book, buying, and trading). You can also hold sneak while right-clicking to cycle through the **shopkeeper object types** (villager, sign, witch, ..).  
Then, right click on a chest to select it, and then right click on another block to place the shopkeeper at that location.

You can also create player shops by using the **/shopkeeper [shop type] [object type]** command while looking at a chest, but this will make the shopkeeper stand on top of the chest.  
[shop type] and [object type] are optional. If not specified, then either your current selection (the one you made via right clicking with the shop-creation item in hand), or the default will be used.

For editing the shop and setting up trades see the [[Shop-Setup section|Creating-Shops#shop-setup]] below.

## Shop setup

Once you have created your shop (admin or player), you can specify the trades and customize it further. This section describes the available setup options common to most shop types.

### Opening the "Editor Window"

By right-clicking on the shopkeeper while sneaking, you can open the shop's "Editor Window". This will look like a regular chest inventory, but it has a couple of special icons. Those represent buttons you can click to perform certain actions on the shopkeeper.

Example of the (empty) admin shop editor window:  
[[images/setup/admin-shop-editor-empty.png]]

### Renaming the shop

To set the shop's name, click the name tag and then type the new name into the chat.

The new name gets verified using a regular expression specified in the [[config|Configuration]]. This regular expression specifies the allowed characters, as well as the allowed minimum and maximum length of the name.  

### Changing the object variant

Some shop object types provide multiple variants you can select from inside the editor window. For example, for a villager shopkeeper you can cycle through the villager professions by clicking on the wool block.

### Deleting the shop

If you want to delete the shopkeeper, you can click on the bone in the bottom-right corner. Be careful, there is no undo!

### Setting up the trades

The setup of trades is different for each shop type. See [[Admin Shop Setup]] and [[Player Shop Setup]].
