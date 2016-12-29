WIP TEST ETC

> Minecraft and bukkit don't work with item names, instead they internally use _id values_ and a _language file_.
> Bukkit can in fact only see an item's displayName if there is itemMetaData available.
> An item is only given a displayName once it has been in an anvil. 
> If the text of an item in minecraft didn't come from the language file, it will be displayed italic.
> If you were to add a custom item, of course you wouldn't want the italic text