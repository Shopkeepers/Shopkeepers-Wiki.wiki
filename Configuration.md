Usually the default config should already come with sane default values to let Shopkeepers work right out the box after installation. If you want to make adjustments, this page should contain all the information you need for that. If you run into issues with your customized configuration, try if the issue persists when using the default configuration.

An always up-to-date version of the default configuration file can also be found [[here | https://github.com/Shopkeepers/Shopkeepers/blob/master/src/main/resources/config.yml]].

### General

Option | Default | Description
--- | --- | ---
`file-encoding` | `UTF-8` | The type of encoding to use for the save file. If empty, your system's default encoding will be used. If you have issues with the save file, such as special characters not being saved correctly, try setting this option to something like `UTF-8`.
`debug` | `false` | The initial debugging state of the plugin.
`disable-other-villagers` | `false` | Whether to prevent trading with other villagers that are not shopkeepers.
`hire-other-villagers` | `false` | Whether other villagers that are not shopkeepers can be hired.
`block-villager-spawns` | `false` | Whether to block all regular villagers from spawning.
`enable-spawn-verifier` | `false` | If this is `true`, the plugin will periodically verify that all shopkeepers that should be spawned are present. This should only be enabled if you have problems with shopkeepers disappearing.
`enable-purchase-logging` | `false` | If this is `true`, all shopkeeper purchases will be logged to csv files in the Shopkeepers plugin folder.
`save-instantly` | `true` | If this is `true`, the save file will be written every time a change is made. If this is `false`, saving will occur at 5 minute intervals. If you have a large server with many players and/or many shopkeepers, it might be a good idea to set this to `false`.
`protect-chests` | `true` | Whether to protect player shop chests from being broken.
`delete-shopkeeper-on-break-chest` | `false` | Whether to delete player shopkeepers when their backing chest is broken.
`max-shops-per-player` | `0` | The maximum number of shops a player can have by default. Set to `0` to allow any number of shops.
`max-shops-perm-options` | `'5,15,25'` | A list of permission nodes that can be used to set the maximum number of shops for a specific player. Use the `shopkeeper.maxshops.<count>` permission node pattern to use this feature.
`max-chest-distance` | `15` | The maximum distance a player shopkeeper can be placed from its backing chest. This cannot be higher than `50`.
`prevent-trading-with-own-shop` | `true` | Whether to prevent players from making purchases from their own shopkeepers. Keeping this enabled is recommended.
`prevent-trading-while-owner-is-online` | `false` | With this enabled player shopkeepers don't trade while their owner is online. This might be useful for role-playing servers, which wish to force players to trade with each other directly while being online.
`silence-living-shop-entities` | `true` | Whether mob shopkeepers make sounds.
`use-strict-item-comparison` | `false` | Minecraft allows trading of not fully matching items in some situations (ex. items with additional data are accepted). With this enabled, Shopkeepers will always check that the traded items are fully matching and it will prevent the trade once the player tries to pickup the item from the trading result slot.

### Plugin Compatibility

Option | Default | Description
--- | --- | ---
`bypass-spawn-blocking` | `true` | If this is `true`, Shopkeepers tries to bypass other plugins which deny mob spawning (ex. land protection plugins).
`bypass-shop-interaction-blocking` | `false` | If this is `true`, Shopkeepers tries to bypass other plugins which deny interaction with the shopkeepers.
`enable-world-guard-restrictions` | `false` | If this is `true`, players will only be able to place shopkeepers where they have permission from WorldGuard to build or where the `allow-shop` flag is set.
`require-world-guard-allow-shop-flag` | `false` | If this is `true` (additionally to the `enable-world-guard-restrictions` above), players will only be able to place shopkeepers in regions with the `allow-shop` flag set, but nowhere else. However, players will still require chest access for shop-setup to work. And in case they can't place chests in the affected region, shop chests need to be pre-setup by someone else and the `require-chest-recently-placed` setting needs to be disabled.
`enable-towny-restrictions` | `false` | If this is `true`, players will only be able to place shopkeepers in places that have been designated as commercial areas by Towny.

### Shop Creation

Option | Default | Description
--- | --- | ---
`shop-creation-item` | `MONSTER_EGG` | The item type used to create player shops.
`shop-creation-item-data` | `0` | The data value of the shop-creation item. `-1` to ignore the data value.
`shop-creation-item-name` | `''` | The display name of the shop-creation item. Empty to ignore.
`shop-creation-item-lore` | `[]` | The item lore for the shop-creation item. Empty to ignore.
`shop-creation-item-spawn-egg-entity-type` | `VILLAGER` | The required spawn egg mob type of the shop-creation item (if the item is a spawn egg). Empty to ignore, or invalid (ex. whitespace `' '`) to only accept empty spawn eggs (without any entity type assigned).
`prevent-shop-creation-item-regular-usage` | `false` | Whether to prevent normal usage of the shop-creation item. Players with the bypass permission (usually admins) can bypass this.
`deleting-player-shop-returns-creation-item` | `false` | Whether clicking the delete button of a player shop gives the player the shop-creation item back.
`create-player-shop-with-command` | `true` | Whether to allow creating player shops with the /shopkeeper command.
`require-chest-recently-placed` | `true` | Whether the selected chest must be recently placed by the player attempting to create the shopkeeper.
`simulate-right-click-on-command` | `true` | This enables compatibility with other plugins that might restrict chest access.

### Shop (Object) Types

Option | Default | Description
--- | --- | ---
`enabled-living-shops` | (see [the default config](https://github.com/blablubbabc/Shopkeepers/blob/master/src/main/resources/config.yml)) | A list of mob types which can be used for shopkeepers. Adding new mob types to the defaults here is unsupported, as some mob types might not properly work and can cause all kinds of issues.
`enable-citizen-shops` | `false` | Whether to allow citizen (npc) shops. Requires the plugin [Citizens](https://www.spigotmc.org/resources/citizens.13811/).
`enable-sign-shops` | `true` | Whether to allow sign shops.
`sign-shop-first-line` | `[SHOP]` | The first line of a sign shop.
`show-nameplates` | `true` | Whether to show nameplates of entity shops.
`always-show-nameplates` | `false` | Whether to always show nameplates. If this is `false`, nameplates will only be shown when looking at the shopkeeper. This might no longer work since MC 1.8.
`nameplate-prefix` | `&a` | The prefix for nameplates (to help distinguish them from players).
`name-regex` | `'[A-Za-z0-9 ]{3,25}'` | A regular expression used to validate shopkeeper names. See below for more info.

### Name Regex

This option will accept any regular expression. For detailed information on the regular expression format see the [[java documentation|http://docs.oracle.com/javase/9/docs/api/java/util/regex/Pattern.html]]. If you don't know regular expressions, here are a few examples:

Regex | Description
--- | ---
`'[A-Za-z0-9 ]{3,25}'` | The default. Allows letters and numbers, from 3 to 25 characters long.
`'[A-Za-z0-9& ]{3,25}'` | Same as the default, but allows the ampersand which enables color codes.
`'.*'` | Allows everything.

### Editor

Option | Default | Description
--- | --- | ---
`editor-title` | `Shopkeeper Editor` | The window title for the shopkeeper editor.
`name-item` | `ANVIL` | The item type to use for the set-name button.
`name-item-data` | `0` | The data value for the set-name button item.
`delete-item` | `BONE` | The item id to use for the delete button.
`delete-item-data` | `0` | The data value for the delete button item.

### Hiring

Option | Default | Description
--- | --- | ---
`hire-item` | `EMERALD` | The item type to use for the hire cost item and hire button.
`hire-item-data` | `0` | The required data value of the hire cost item. -1 to ignore.
`hire-item-name` | `''` | The required item name for the hire cost item. Empty to ignore.	 
`hire-item-lore` | `[]` | The required item lore for the hire cost item. Empty to ignore.	 
`for-hire-title` | `For Hire` | The window title for the hire window.
`hire-other-villagers-costs` | `1` | The cost for hiring normal villagers (turning them into shopkeepers).

### Currencies

Option | Default | Description
--- | --- | ---
`currency-item` | `EMERALD` | The item id for player shop currency.
`currency-item-data` | `0` | The data value for player shop currency. -1 to ignore.
`currency-item-name` | `''` | The item name for the currency item. Empty to ignore.
`currency-item-lore` | `[]` | The item lore for the currency item. Empty to ignore.
`zero-currency-item` | `BARRIER` | The item type for the placeholder when a player has not set a cost for an item.
`zero-currency-item-data` | `0` | The data value for the zero currency item.
`zero-currency-item-name` | `''` | The item name for the zero currency item.
`zero-currency-item-lore` | `[]` | The item lore for the zero currency item.
`high-currency-item` | `EMERALD_BLOCK` | The item id for a second, higher-value player shop currency. Set to 0 to disable the second currency.
`high-currency-item-data` | `0` | The data value for the second currency. -1 to ignore.
`high-currency-item-name` | `''` | The item name for the second currency item. Empty to ignore.
`high-currency-item-lore` | `[]` | The item lore for the second currency item. Empty to ignore.
`high-currency-value` | `9` | The value of the second currency, based on the first currency.
`high-currency-min-cost` | `20` | The second currency will only be used if an item's cost is higher than this value.
`high-zero-currency-item` | `BARRIER` | The item type for the placeholder when a player has not set a second currency cost for an item.
`high-zero-currency-item-data` | `0` | The data value for the zero second currency item.
`high-zero-currency-item-name` | `''` | The item name for the zero second currency item.
`high-zero-currency-item-lore` | `[]` | The item lore for the zero second currency item.
`tax-rate` | `0` | The percentage that should be removed from shop earnings.
`tax-round-up` | `false` | Whether to round up instead of round down when calculating how much the tax on a transaction is.