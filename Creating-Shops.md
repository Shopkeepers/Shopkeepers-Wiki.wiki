Shopkeepers supports different types of admin and player shops, which differentiate in how their trades are setup, and where they get their supplies from.  
And Shopkeepers supports a wide range of object types, which represent the shop in the world.

## Shop Types

The default available **admin shop types** are: only **admin** currently.  
The default available **player shop types** are: **normal** (alias **sell**), **buy**, **trade**, **book**.  
Each shop type comes with slightly different setup for specifying their trades.

For each shop type there is a permission node a player needs to have in order to create shops of that type. See the [[Permissions Page|Permissions]].

## Object Types

Object types are the things which represent the shop in the world, ex. the villager entity by default.  
The default available object types are: **sign**, **citizen** (alias **npc**), or the **mob name** for all currently supported mob types.

For each object type there is a permission node a player needs to have in order to create shops with that object type. See the [[Permissions Page|Permissions]].  
Additionally, each object type can be globally disabled in the config. See the [[Configuration Page|Configuration]]. Some object types might be disabled by default.

Every shopkeeper entity's AI will be overwritten so it doesn't wander away and is invulnerable to damage. It will also teleport back to its spawn location after a few seconds if it gets bumped out of place.

You can find more specific information about the Citizens shopkeepers [[here|Citizen Shopkeepers]].

## Admin shops

Admin shops have infinite supplies and can trade any items you want them to trade.

To create an admin shop, just use the command **/shopkeeper [object type]** while looking at a (non-chest) block. A shopkeeper will be spawned at the block you are looking at.

## Player shops

Player shops pull their supply from a chest.

To create a player shop, you will need a **villager spawn egg** (or whatever item is defined in the config file). Make sure that you are not in creative mode when creating the shop.  
First, you can right-click in air (not on a block) to cycle through the different **shop types** (normal, book, buying, and trading). You can also hold sneak while right-clicking to cycle through the **shopkeeper object types** (villager, sign, witch, ..).  
Then, right click on a chest to select it, and then right click on another block to place the shopkeeper at that location.

You can also create player shops by using the **/shopkeeper [shop type] [object type]** command while looking at a chest, but this will make the shopkeeper stand on top of the chest.  
[shop type] and [object type] are optional. If not specified, then either your current selection (the one you made via right clicking with the shop-creation item in hand), or the default will be used.





