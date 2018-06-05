# Table of contents
* [Why can't I buy stuff from my shop?](Frequently-Asked-Questions#why-cant-i-buy-stuff-from-my-shop)
* [The trade's result item doesn't show up!](Frequently-Asked-Questions#the-trades-result-item-doesnt-show-up)
* [The shop doesn't accept my head items!](Frequently-Asked-Questions#the-shop-doesnt-accept-my-head-items)
* [I can't take the item out of the trade result slot!](Frequently-Asked-Questions#i-cant-take-the-item-out-of-the-trade-result-slot)
* [Colors don't seem to be working in the config! They turn into weird characters!](Frequently-Asked-Questions#colors-dont-seem-to-be-working-in-the-config-they-turn-into-weird-characters)
* [I can't use color codes for shopkeeper names!](Frequently-Asked-Questions#i-cant-use-color-codes-for-shopkeeper-names)
* [Will you add support for currency plugins (integrate with Vault)?](Frequently-Asked-Questions#will-you-add-support-for-currency-plugins-integrate-with-vault)
* [How can I get shopkeepers to spawn when some other plugin like WorldGuard blocks them?](Frequently-Asked-Questions#how-can-i-get-shopkeepers-to-spawn-when-some-other-plugin-like-worldguard-blocks-them)
* [Can I have more than eight trades on a shopkeeper?](Frequently-Asked-Questions#can-i-have-more-than-eight-trades-on-a-shopkeeper)
* [Can you instead just rebalance, or let admins configure the trade options of regular villagers?](Frequently-Asked-Questions#can-you-instead-just-rebalance-or-let-admins-configure-the-trade-options-of-regular-villagers)
* [My server's timings report shows that Shopkeepers is using lots of my server's processing time!](Frequently-Asked-Questions#my-servers-timings-report-shows-that-shopkeepers-is-using-lots-of-my-servers-processing-time)
* [Oh wise Nisovin, how can I create a successful economy?](Frequently-Asked-Questions#oh-wise-nisovin-how-can-i-create-a-successful-economy)
* [I am a plugin developer: How can I check if a given entity is a shopkeeper?](Frequently-Asked-Questions#i-am-a-plugin-developer-how-can-i-check-if-a-given-entity-is-a-shopkeeper)
* [Can I see the source code?](Frequently-Asked-Questions#can-i-see-the-source-code)
* [I have a different question or issue!](Frequently-Asked-Questions#i-have-a-different-question-or-issue)


### Why can't I buy stuff from my shop?

You cannot buy items from your own player shop. This restriction is in place to help reduce duplication bugs if and when they arise. It doesn't completely prevent them, but it helps keep them from being obvious.

There is a configuration option for this though: ```prevent-trading-with-own-shop```

### The trade's result item doesn't show up!

The items offered for the trade probably don't match the required items. Minecraft requires that the offered items contain the same internal data as the required items.

Not all of this internal item data might be visible to the player: You might have to use tools to compare the internal data of the items involved (ex. the plugin [PowerNBT](https://www.spigotmc.org/resources/powernbt.9098/)).

Often those types of issues are caused when slightly differing variants of the same item are somehow being created on your server. Some plugins might for example add internal data to the items they create, in order to track the source, owner, or other information together with the item.

If you enable the debug mode you might get detailed additional information in the console log when a certain trade fails.

### The shop doesn't accept my head items!

On older server versions Shopkeepers might not support setting up trades that involve head items with custom textures, because of an bug inside Spigot, that would cause Shopkeepers' save data to become corrupt when attempting to save such an item. If you want to test whether your server versions supports those head items (on your own risk!), there is a config setting for that: ```skip-custom-head-saving```

**Another issue you might run into with head items though:**  
Head items might fetch updated texture information from Mojang's servers and then update their internal texture data of the item with that. If this causes your offered head item to no longer match the head item required by the shopkeeper, the shopkeeper might not accept your item for the trade.  
See [The trade's result item doesn't show up!](Frequently-Asked-Questions#the-trades-result-item-doesnt-show-up)

### I can't take the item out of the trade result slot!

If the result item of the trade shows up, but you cannot pick it up, that could be caused by:
* Shopkeeper might not be supporting all kinds of inventory clicks. Try to pick up the item with an ordinary left mouse click.
* There might be a discrepancy between what the server and the client 'see': Make sure that your client's minecraft version matches the server's version and that you are not using any mods.  
Otherwise: Some plugins might be modifying outgoing/incoming communication between the client and the server (ex. protocol-compatibility plugins, or plugins that try to hide some otherwise visible item data from the players, ..). Try if you can reproduce this issue without other plugins on the server, and then figure out which other plugin is causing this issue.

Turning debug mode on might provide additional information in the console log when the trade fails.

### Colors don't seem to be working in the config! They turn into weird characters!

Try setting the file-encoding option in the config file to "UTF-8". And make sure that your config is encoded in UTF-8. You can for example use [NotepadPlusPlus](https://notepad-plus-plus.org/) to see and edit a file's encoding.

### I can't use color codes for shopkeeper names!

Every time a shopkeeper is renamed the new name get validated first. The plugin uses a regular expression for this validation which you can find and edit in the config file. This regular expression specifies which characters can be used for the name and how long the name has to be at least and at maximum. By default this regular expression might not contain the color code character `&`. So in order to allow colors for shopkeeper names you have to add that character to the regular expression in the config.

### Will you add support for currency plugins (integrate with Vault)?

No, sorry. The trading interface is really designed for item trades only. For example, the purchase item doesn't even show up until you've put in the item cost required. As an alternative, you could use another plugin to create some sort of bank, where you would buy and sell emeralds for virtual currency. In this way players could deposit and withdraw emeralds for shopping. You may also be interested in the plugin [Gringotts](https://dev.bukkit.org/projects/gringotts) or [GoldIsMoney](https://dev.bukkit.org/projects/goldismoney).

### How can I get shopkeepers to spawn when some other plugin like WorldGuard blocks them?

You could first try if it works when you enable the setting `bypass-spawn-blocking` in the shopkeeper config. If that doesn't work you will have to search for a setting in the other plugin which allows disabling this spawn blocking.  
WorldGuard for example has a [configuration option](http://wiki.sk89q.com/wiki/WorldGuard/Configuration/Bukkit) to specify which mob types it blocks from spawning. The option is under mobs, called `block-creature-spawn`. If it is empty, you will need to add in all of the creature types you wish to block, making sure you leave out Villager. Another option is to set WorldGuard's `block-plugin-spawning` option (also under mobs) to `false`, but this may have other side effects.

### Can I have more than eight trades on a shopkeeper?

I feel like eight trades is plenty to have on one shopkeeper, and that it would be best to set up multiple shopkeepers if you need to have more items for sale. However, if you insist, it is possible, just more work.

For player shopkeepers, it's actually fairly easy. The cost setup will show the first eight item types in the chest. So, just set up the costs for those items, then rearrange the items in the chest. You will then be able to set up the costs for the other items.

For admin shopkeepers, the only way is to modify the save.yml file and add the options manually. Please note that I do not support doing this. If you try to do this and mess up your save file, you'll have to fix it on your own. In my opinion, you shouldn't do this anyway. It is a lot more user-friendly to have multiple shopkeepers with various categories of items (probably indicated by nearby signs).

### Can you instead just rebalance, or let admins configure the trade options of regular villagers?

There is another plugin that offers villager trade rebalancing as well as custom trade options, you can find it here: http://dev.bukkit.org/server-mods/rebalance-villagers/

### My server's timings report shows that Shopkeepers is using lots of my server's processing time!

Before giving you performance tips, there are a few aspects you might want to be aware of when interpreting the Shopkeepers timings:  
* Take a look at how often a slow task is actually getting run (PerTick and Count). If the task gets run very infrequently, its performance impact should not worry you too much. For example: Some tasks might only get run at the very beginning of the plugin starting (or when you reload the plugin). Other heavy tasks might get run every time the server saves your world data (which on its own is usually pretty slow already).
* If the task in question is indeed getting run frequently, then it is problably one of the following things:
  * 'LivingEntityAI' responsible for handling entity gravity and the look-at-nearby-players behavior.  
     Shopkeeper entities have their minecraft AI disabled by default, so this is responsible for keeping an absolute minimum amount of behavior for the shopkeeper entities. On previous versions the plugin was disabling most of the entity AI and then let minecraft handle the remaining things. However, even then minecraft would still perform some AI tasks in the background that are not required for shopkeeper entities (villagers would for example periodically search for nearby villages, and even cause additional chunk loading by that).  
    You can switch to the old AI handling with the setting 'use-legacy-mob-behavior' and then compare the overall performance of your server before and after this change. In either case the performance impact of the shopkeeper entities should be lower than those of naturally spawned minecraft entities. But with the Shopkeepers plugin handling some of the behavior of the shopkeeper entities, you should be able to observe a benefit to your server's overall performance (due to the decreased time minecraft spends with entity ticking and other background tasks).
  * 'WorldListener' reacting to chunk loads and spawning the corresponding shopkeepers.  
    If you have chunks with many shopkeepers, those will naturally require more work to load. If this really impacts your server somehow, then you probably have excessive amounts of shopkeepers in a very small area. Try if you can reduce the number of shopkeepers in the affected area.  
    Maybe instead of having one dense market area for all your players' shops, consider having several across the world and limit the amount of shops that players can create there, or let your players create shops more freely across the world. However, keep in mind that spreading your players also means increasing the amount of loaded chunks. So this involves balancing your server's overall average performance with potential peak performance issues you have with certain dense areas.  
    You can also limit the amount of shops players can create in total via a config setting and permission nodes. So players are forced to removed unneeded shops again. And there is also a setting to automatically remove shops of players that haven't visited the server in a long time (though this comes with the drawback of an increased startup time).
  * Sign shops reacting to block physic updates.  
    Block physic updates happen quite frequently in minecraft. The Shopkeepers plugin has to react to them in order to prevent sign shops from getting destroyed. If this is an issue on your server, consider reducing the number of block physic updates (for example detect and prevent rapidly and constantly running redstone clocks), or disable sign shops altogether in the config.
  * Saving of shopkeeper data.  
    By default the plugin saves the shopkeepers data every time a player edits a shopkeeper. If you have many players constantly interacting with shopkeepers, it might beneficial to save the shopkeeper data periodically in batches instead. There is a config setting to disable the instantly saving.

General performance hints: Reducing numbers. Here is a link to a [great blog article](https://www.sk89q.com/2013/03/improving-your-minecraft-servers-performance/) on that.
* Try to reduce the number of loaded chunks and the chunk load frequency.  
  If you have lots of players constantly passing with high speeds through your world and you use a large view distance, you naturally get lots of chunk loading and unloading that needs to be processed. Always keep an eye on minecraft features or plugins which might be causing additional chunk loads in areas with no players, or might prevent chunks from getting unloaded again. The more chunks there are currently loaded, the heavier is the impact of the periodic world saves as well.  
  Maybe consider moving your server's market area far enough away from your server's spawn, so that shopkeepers don't get unnecessarily loaded every time players join your server.
* Try to reduce the number of entities.  
  Every loaded entity in minecraft comes with a certain overhead. Even though Shopkeeper entities have most of their AI disabled, they have a certain overhead as well.

### Oh wise Nisovin, how can I create a successful economy?

Nisovin has actually put a bit of thought into this. You can [[read his opinions here|Creating an Economy]].

### I am a plugin developer: How can I check if a given entity is a shopkeeper?

Every shopkeeper entity should be tagged with the `'shopkeeper'` metadata, so you can check for that.

### Can I see the source code?

Certainly, [here it is](https://github.com/Shopkeepers/Shopkeepers).

## I have a different question or issue!

[Submitting a ticket](https://github.com/Shopkeepers/Shopkeepers/issues) is the best way to get help or report a problem with the plugin.

## Before submitting a ticket:
* Check if your question is already answered in:
  * The [documentation](https://github.com/Shopkeepers/Shopkeepers-Wiki/wiki).
  * The [FAQ](https://github.com/Shopkeepers/Shopkeepers-Wiki/wiki/Frequently-Asked-Questions).
  * The [Known Issues](https://github.com/Shopkeepers/Shopkeepers-Wiki/wiki/Known-Issues).
* Check if there is already [another ticket](https://github.com/Shopkeepers/Shopkeepers/issues) for your issue.

## Before reporting an issue:
* Try to reproduce your issue when using:
  * The latest versions of Spigot and Shopkeepers.
  * No other plugins.
  * No kinds of other server or client mods.

## When reporting an issue:
* Provide the versions you are using of Minecraft, Spigot and Shopkeepers.
* Provide a detailed description of your problem and add as much information as possible which could help reproducing the issue.
* If possible, include **step-by-step instructions** on how to reproduce the issue on a fresh Spigot server.

