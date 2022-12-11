This page describes the YAML format Bukkit/Spigot uses when a plugin saves or loads items to/from files. Shopkeepers for example uses this for storing items inside its `save.yml` file. And the format used for specifying [[items inside the config|Configuration]] is derived from this format as well.

This page requires updating whenever new item meta data is added, or when Bukkit/Spigot changes something on its item serialization. The current version is based on: **1.19.3-R0.1-SNAPSHOT** (11.12.2022)

Depending on the item's type, it can contain different data.

## Data common to all items:
```YAML
path-to-item:
  ==: org.bukkit.inventory.ItemStack
  v: <data version>
  type: <item type name>
  amount: <stack size>
  meta:
    ==: ItemMeta
    meta-type: <meta type id>
    display-name: <display name>
    loc-name: <localized display name>
    lore:
    - <lore line>
    - < .. more lore lines .. >
    custom-model-data: <custom model data integer value>
    BlockStateTag: <serialized block state data> # TODO concretize/example?
    enchants:
      <enchantment name>: <enchantment level>
      < .. more enchantment entries .. >
    attribute-modifiers:
      <attribute name>:
      - ==: org.bukkit.attribute.AttributeModifier
        amount: <amount>
        name: <modifier name>
        uuid: <modifier uuid>
        operation: <operation id>
      - < .. more attribute modifiers .. >
      < .. more attributes .. >
    repair-cost: <repair penalty>
    ItemFlags:
    - <item flag name>
    - < .. more item flag names .. >
    Unbreakable: <true|false>
    Damage: <damage value>
    internal: <unhandled data compressed as base64 text>
    PublicBukkitValues: <any custom plugin stored data> # TODO concretize/example?
```
The `data version` depends on the used server version and determines the item data migrations performed by the server when the item gets loaded. There is no documentation available for this.  
Available item type names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html  
Available enchantment names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html  
Available item flag names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html  
Available attribute names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html  
Minecraft's default attribute modifier names and uuids: https://minecraft.fandom.com/Attribute  
Attribute modifier operation ids: https://minecraft.fandom.com/Attribute#Operations  

Note that the display name and lore use Minecraft's color code character `§` (instead of `&`).

Certain items can additionally contain more specific data inside the `meta` section. Their `meta-type` ids and the data they store are described next one by one.  
Every time some item contains any data which is not explicitly listed here, this data is getting stored inside the unhandled `internal` data mentioned above. There is no documentation for how this data looks like.

## Items not explicitly listed here:
**Meta type id:** `UNSPECIFIC`

These items only store the common data as it has been described above.

## Armor stand:
**Meta type id:** `ARMOR_STAND`  

The item's entity tag is stored within the general `internal` data of the item.

## Banner:
**Meta type id:** `BANNER`  
```YAML
base-color: <color name>
patterns:
- ==: Pattern
  color: <color name>
  pattern: <pattern code>
- < .. more patterns .. >
```
Available color names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html  
Available pattern codes: http://minecraft.fandom.com/Banner/Patterns  

## Block entities:
**Meta type id:** `TILE_ENTITY`  
```YAML
blockMaterial: <item type>
```
It seems like the `blockMaterial` entry can be omitted and gets automatically restored by the server when the item gets loaded.  
List of existing block entities: http://minecraft.fandom.com/Block_entity  
They currently store all their data inside the `internal` data.

## Writable book (book-and-quill):
**Meta type id:** `BOOK`  
```YAML
title: <book title>
author: <author name>
pages:
- <page text>
- < .. more pages .. >
generation: <generation code>
```
Book generation codes: http://minecraft.fandom.com/Written_book#Data_values  

## Written book:
**Meta type id:** `BOOK_SIGNED`  
This stores the same data as unsigned (writable/book-and-quill) book items.

## Skull:
**Meta type id:** `SKULL`  
```YAML
skull-owner: <skull profile name>
```
Only the profile name (instead of uuid and/or texture) seems to get stored currently.

## Leather armor:
**Meta type id:** `LEATHER_ARMOR`  
```YAML
color:
  ==: Color
  RED: <red value>
  GREEN: <green value>
  BLUE: <blue value>
```
The color values are numbers between `0` and `255`.

## Filled maps:
**Meta type id:** `MAP`  
```YAML
scaling: <true|false>
display-loc-name: <location name>
display-map-color:
  ==: Color
  RED: <red value>
  GREEN: <green value>
  BLUE: <blue value>
```
The color values are numbers between `0` and `255`.

## Potions and tipped arrows:
**Meta type id:** `POTION`  
```YAML
potion-type: <potion type name>
custom-color:
  ==: Color
  RED: <red value>
  GREEN: <green value>
  BLUE: <blue value>
custom-effects:
- ==: PotionEffect
  effect: <effect type id>
  duration: <duration>
  amplifier: <amplifier>
  ambient: <true|false>
  has-particles: <true|false>
- < .. more potion effects .. >
```
Available potion type names: http://minecraft.fandom.com/Potion#Data_values  
The color values are numbers between `0` and `255`.  
Available potion effect type ids and other related information to potion effects: http://minecraft.fandom.com/Effect

## Spawn egg:
**Meta type id:** `SPAWN_EGG`  
Since MC 1.13, the entity type is defined by the spawn egg's item type.  
Any additional entity data is stored inside the `internal` data.

## Enchanted book:
**Meta type id:** `ENCHANTED`  
```YAML
stored-enchants:
  <enchantment id>: <enchantment level>
  < .. more enchantment entries ..>
```
Available enchantment names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html

## Firework rocket:
**Meta type id:** `FIREWORK`  
```YAML
firework-effects:
- ==: Firework
  flicker: <true|false>
  trail: <true|false>
  colors:
  - ==: Color
    RED: <red value>
    GREEN: <green value>
    BLUE: <blue value>
  - < .. more colors .. >
  fade-colors:
  - ==: Color
    RED: <red value>
    GREEN: <green value>
    BLUE: <blue value>
  - < .. more colors .. >
  type: <firework effect type name>
- < .. more firework effects .. >
power: <power>
```
The color values are numbers between `0` and `255`.  
Power is a number between `0` and `127`. Each power is approximately half a second of flight time.  
Available firework effect type names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html

## Firework star:
**Meta type id:** `FIREWORK_EFFECT`  
```YAML
firework-effect:
  ==: Firework
  flicker: <true|false>
  trail: <true|false>
  colors:
  - ==: Color
    RED: <red value>
    GREEN: <green value>
    BLUE: <blue value>
  - < .. more colors .. >
  fade-colors:
  - ==: Color
    RED: <red value>
    GREEN: <green value>
    BLUE: <blue value>
  - < .. more colors .. >
  type: <firework effect type name>
```
The color values are numbers between `0` and `255`.  
Available firework effect type names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html

## Knowledge book:
**Meta type id:** `KNOWLEDGE_BOOK`  
```YAML
Recipes:
- <namespace>:<key>
- <namespace>:<key>
```

## Tropical fish bucket:
**Meta type id:** `TROPICAL_FISH_BUCKET`  
```YAML
fish-variant: <variant integer>
```
The variant determines the shape, pattern, pattern color, body color and name of the stored fish. See: https://minecraft.fandom.com/wiki/Tropical_Fish#Entity_data

Fish buckets can also store an entity tag in their `internal` data.

## Crossbow:
**Meta type id:** `CROSSBOW`
```YAML
charged: <true|false>
charged-projectiles:
- <serialized arrow item (uses the same format as described on this page)>
- < .. more serialized arrow items .. >
```

## Compass:
**Meta type id:** `COMPASS`
```YAML
LodestonePosWorld: <lodestone world name>
LodestonePosX: <lodestone x coordinate>
LodestonePosY: <lodestone y coordinate>
LodestonePosZ: <lodestone z coordinate>
LodestoneTracked: <true|false>
```

## Bundle:
**Meta type id:** `BUNDLE`
```YAML
items:
- <ItemStack>
- <More ItemStacks ..>
```

## Axolotl bucket:
**Meta type id:** `AXOLOTL_BUCKET`
```YAML
axolotl-variant: <variant integer>
```
Axolotl buckets can also store an entity tag in their `internal` data.

## Other items with entity tag (item frame, cod/pufferfish/salmon buckets, painting):
**Meta type id:** `ENTITY_TAG`

The item's entity tag (eg. item frame's invisibility flag, etc.) is stored within the general `internal` data of the item.
