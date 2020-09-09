Shopkeepers supports different types of admin and player shops, which differentiate in how their trades are setup and where they get their supplies from.  
And Shopkeepers supports a wide range of object types, which represent the shop in the world.

## Shop Types

The default available **admin shop types** are: Only **admin** currently.  
The default available **player shop types** are: **selling**, **buying**, **trading**, **book**.  
The setup of the trades slightly differs for each shop type. See [[Admin Shop Setup]] and [[Player Shop Setup]].

In order to create shops of a certain type, the player is required to have the permission node specific to that shop type. See the [[Permissions Page|Permissions]].

## Object Types

Object types are the things which represent the shop in the world, ex. the villager entity by default.  
The default available object types are: **sign**, **npc** (alias **citizen**), or the **mob name** for all currently supported and enabled mob types.

For each object type there is a permission node a player needs to have in order to be able to create shops with that object type. See the [[Permissions Page|Permissions]].  
Additionally, each object type can be globally disabled inside the config. See the [[Configuration Page|Configuration]]. Some object types might be disabled by default.

### Available mob types

You can theoretically try to use any mob type as shopkeeper entity. **However**, not all mob types will actually properly work: While some might only show some weird but harmless behavior, others might cause more serious issues to your server or save data.

Therefore, only a small tested subset of the available mob types are currently enabled by default.  
If you want to try out (**on your own risk**) if another mob type works as shopkeeper entity, you will have to manually enable it inside the [[config|Configuration]]. You can find a list of all available entity type names in [Spigot's documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) (Note: This list contains the names of all entity types the server knows about, not only living entities / mobs).

Also, each of these enabled mob types can only be used if the player has the required permission node: `shopkeeper.entity.<mobtype>` (or `shopkeeper.entity.*` for access to all enabled mob types). Example: `shopkeeper.entity.villager`  
However, by default players are able to use all of the enabled mob types (permission `shopkeeper.entity.*`).

Every shopkeeper entity's AI will be overwritten so it doesn't wander away and is invulnerable to damage. It will also teleport back to its spawn location after a few seconds if it gets bumped out of place.

If you want to use other entity types you might want to try out Shopkeeper's integration with the Citizens plugin! You can find more information about that [[here|Citizens Shopkeepers]].

## Shop creation

### Admin shops

Admin shops have infinite supplies and can trade any items you want them to trade.

To create an admin shop, just use the command **`/shopkeeper [object type]`** while looking at a (non-chest) block. A shopkeeper will be spawned at the block you are looking at.

For editing the shop and setting up trades see [[Editing Shops]] and [[Admin Shop Setup]].

### Player shops

Player shops pull their supply from a chest.

To create a player shop, you will need to hold the **`shop-creation-item`** in hand (see the [[Configuration]]). By default this is a **villager spawn egg with display name `&aShopkeeper`**. You can give yourself this item by using the command **`/shopkeeper give`**.  

Make sure that you are **not in creative mode** when creating the shop.  

First, you can right-click in air (not on a block) to cycle through the different **shop types** (selling, buying, trading, book). You can also hold sneak while right-clicking to cycle through the **shopkeeper object types** (villager, sign, witch, ..).  
Then, right click on a chest to select it, and then right click on another block to place the shopkeeper at that location.

If enabled in the [[config|Configuration]] (setting `create-player-shop-with-command`, disabled by default), then you can also create player shops by using the **`/shopkeeper [shop type] [object type]`** command **while looking at a chest**. This will make the shopkeeper spawn at the targetted side of the chest.
[shop type] and [object type] are optional. If not specified, then either your current selection (the one you made via right clicking with the shop-creation item in hand), or the default will be used.

For editing the shop and setting up trades see [[Editing Shops]] and [[Player Shop Setup]].
