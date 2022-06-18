Default Group
* Money - logs each player’s balance on 3 occasions. Join, leave, and periodic. Periodic is every 15 minutes on default.
* Leash - has a state, and shows players attaching and detaching leads to and from entities, as well as tethering and untethering them to fence posts.
* Session - logs players joining and leaving the server. Used for “/ap playtime” lookups. 
* Kick - Logs when a player is kicked from the server on a Spigot level. This does not log when a player is kicked on the Bungee level.
* Shop - Logs ChestShop and server shop transactions
* Alert - Logs AntiSync alerts from players.
* Respawn - Logs when a player respawns after dying.
* Xraycheck - Tracks results of xray checks. The target signifies suspicion level. Higher = more suspicious.
* Censor - Logs when a player triggers the chat filter.
* Bucket - Logs when a player picks up or deposits an entity from a bucket.
* Consume - Logs when a player consumes an item. (e.g food, potions, etc.)
* Recover - Logs when a player’s inventory is recovered from a backup.
* Mount - Logs when a player mounts or unmounts an entity.
* MSG - This action is only logged on the bungee/proxy side of the plugin (/apb) and logs any PM between players.
* Spam Group
* Pos - Logs each player’s position every 10 seconds.
* Hurt - Logs every event of damage between entities, including drops.
* Inv - Logs a player opening or closing an inventory. Also logs the number of items in the inventory.
* Land - Logs when a projectile lands, such as a trident or arrow. Useful for tracking down lost tridents.
* Command - Logs all commands executed by all players.
* Kill - Logs all kills between entities.
* Abandoned
* IgnoreAbandoned - Logs when a player opens a chest in wilderness that is not abandoned. If the log is from this type of event, there is no target. This action also logs every instance of a player using /abandoned, as well as setting the target in this case as the result of the command. For instance, if a player is warned that an area is not abandoned, the target will be “warn,” otherwise it will be “clear”
* Long-Term Group
* IP - Logs each unique IP address for a player, per UUID. Looking up a player under this action will list all IP addresses they’ve used to connect to the server.
* Inventory Group
* Inventory - Logs each player’s inventory on 3 occasions. Join, leave, and period. Periodic is every hour, starting at login. These are able to be viewed, recovered, and edited, depending on permissions.
* Launch - Logs launching of projectiles, such as tridents and arrows.
* Grab - Logs picking up of projectiles.
* Itemframe - Logs adding and removing items from item frames. The item view can be manually removed, given permission.
* Drop - Logs item drops with a view. 

