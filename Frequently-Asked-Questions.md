#### Something's gone wrong! I have a problem! Will you please help me?

[Submitting a ticket](https://github.com/Shopkeepers/Shopkeepers/issues) is the best way to get help or report a problem with the plugin. Please provide the version you are using of both Craftbukkit/Spigot and Shopkeepers, and thoroughly describe the problem you are having, including step-by-step instructions on how to reproduce the problem.  

Also try if you can reproduce your issue when using the latest version of Spigot, Shopkeepers and no other plugins. This can already give insights on whether your server version or another plugin is involved in the issue.

#### My shop isn't working! Why can't I buy stuff from my shop?

You cannot buy items from your own player shop. This restriction is in place to help reduce duplication bugs if and when they arise. It doesn't completely prevent them, but it helps keep them from being obvious.

#### A shop isn't working! I can't take the item out of the trade result slot!

The items offered for the trade probably don't match the required items. Minecraft requires that the offered items contain the same internal data as the required items. Not all of this internal data might be visible to the player. Those types of issues are often caused by either a bug with the server version you are using, or another plugin is interfering (ex. by creating items with slightly different internal data).  
If you turn debug mode on you might get detailed additional information in the console log when a certain trade fails.

Try if you can reproduce your issue when using the latest version of Spigot, Shopkeepers and no other plugins. This can already help narrowing the issue down.

#### Why don't colors seem to be working in the config? They seem to turn into weird characters!

Try setting the file-encoding option in the config file to "UTF-8". And make sure that your config is encoded in UTF-8. With [NotepadPlusPlus](https://notepad-plus-plus.org/) (for example) you can see and edit a file's encoding.

#### I can't use color codes for shopkeeper names!

Every time a shopkeeper is renamed the new name get validated first. The plugin uses a regular expression for this validation which you can find and edit in the config file. This regular expression specifies which characters can be used for the name and how long the name has to be at least and at maximum. By default this regular expression might not contain the color code character `&`. So in order to allow colors for shopkeeper names you have to add that character to the regular expression in the config.

#### Will you add support for currency plugins (integrate with Vault)?

No, sorry. The trade interface is really designed for item trades only. For example, the purchase item doesn't even show up until you've put in the item cost required. As an alternative, you could use another plugin to create some sort of bank, where you would buy and sell emeralds for virtual currency. In this way players could deposit and withdraw emeralds for shopping. You may also be interested in the plugin [Gringotts](https://dev.bukkit.org/projects/gringotts) or [GoldIsMoney](https://dev.bukkit.org/projects/goldismoney).

#### How can I get shopkeepers to spawn when some other plugin like WorldGuard blocks them?

You could first try if it works when you enable the setting `bypass-spawn-blocking` in the shopkeeper config. If that doesn't work you will have to search for a setting in the other plugin which allows disabling this spawn blocking.  
WorldGuard for example has a [configuration option](http://wiki.sk89q.com/wiki/WorldGuard/Configuration/Bukkit) to specify which mob types it blocks from spawning. The option is under mobs, called `block-creature-spawn`. If it is empty, you will need to add in all of the creature types you wish to block, making sure you leave out Villager. Another option is to set WorldGuard's `block-plugin-spawning` option (also under mobs) to `false`, but this may have other side effects.

#### Can I have more than eight trades on a shopkeeper?

I feel like eight trades is plenty to have on one shopkeeper, and that it would be best to set up multiple shopkeepers if you need to have more items for sale. However, if you insist, it is possible, just more work.

For player shopkeepers, it's actually fairly easy. The cost setup will show the first eight item types in the chest. So, just set up the costs for those items, then rearrange the items in the chest. You will then be able to set up the costs for the other items.

For admin shopkeepers, the only way is to modify the save.yml file and add the options manually. Please note that I do not support doing this. If you try to do this and mess up your save file, you'll have to fix it on your own. In my opinion, you shouldn't do this anyway. It is a lot more user-friendly to have multiple shopkeepers with various categories of items (probably indicated by nearby signs).

#### Can you instead just rebalance the regular villager trade options, or allow admins to configure what trades are possible with regular villagers?

There is another plugin that offers villager trade rebalancing as well as custom trade options, you can find it here: http://dev.bukkit.org/server-mods/rebalance-villagers/

#### Oh wise Nisovin, how can I create a successful economy?

I've actually put a bit of thought into this. You can [[read my opinions here|Creating an Economy]].

#### I am a plugin developer: How can I check if a given entity is a shopkeeper?

Every shopkeeper entity should be tagged with the `'shopkeeper'` metadata, so you can check for that.

#### Can I see the source code?

Certainly, [here it is](https://github.com/Shopkeepers/Shopkeepers).

## Have a different question or issue?

Create a ticket [here](https://github.com/Shopkeepers/Shopkeepers/issues).
