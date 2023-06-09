Actions are sorted into groups. This is mostly transparent to users, except when searching multiple actions at once (i.e `action:kick,session`). When doing this, only actions within the same group may be searched simultaneously. If no action is specified in a lookup, all actions in the default group will be shown.
### default
* Leash - Logs players attaching and detaching leads to and from entities, as well as tethering and untethering them to fence posts.
* Session - Logs players joining and leaving the server. Used for “/ap playtime” lookups. 
* Kick - Logs when a player is kicked from the server on a Spigot level. This does not log when a player is kicked on the Bungee level.
* Shop - Logs ChestShop and server shop transactions
* Mount - Logs when a player mounts or unmounts an entity.
* PluginLoad - Logs when AuxProtect loads/unloads
* Respawn - Logs when a player respawns after dying.
* Consume - Logs when a player consumes an item. (e.g food, potions, etc.)
* Recover - Logs when a player’s inventory is recovered from a backup.
* Money - Logs each player’s balance on 3 occasions. Join, leave, and periodic. Periodic is every 15 minutes on default.
* Gamemode - Logs when a player changes gamemodes.
* Tame - Logs when an entity is tamed by a player.
* Jobs - Logs income/xp from the Jobs Reborn plugin.
* Pay - Logs Essentials payments between players
* Lightning - Logs environmental lightning strikes
* Explode - Logs entity explosions, such as creepers and TNT.
* Nametag - Logs when a player uses a nametag on an entity.
### spam
* Hurt - Logs every event of damage between entities, including drops.
* Inv - _(not to be confused with inventory)_ - Logs a player opening or closing an inventory. Also logs the number of items in the inventory. This is useful to find stealing from animal inventories.
* Kill - Logs all kills between entities.
* Land - Logs when a projectile lands, such as a trident or arrow. Useful for tracking down lost tridents.
* Elytra - Logs when a player starts and stops elytra flight.
* Totem - Logs when a player would have died but used a totem of undying.
### longterm
* IP - Logs each unique IP address for a player, per UUID. Looking up a player under this action will list all IP addresses they’ve used to connect to the server.
* Username - Logs each unique username a player has had on the server.
* TownyName - Logs each unique name of a town from the Towny plugin.
### inventory
* Inventory - _(not to be confused with inv)_ - Logs each player’s inventory on 3 occasions. Join, leave, and period. Periodic is every hour, starting at login. These are able to be viewed, recovered, and edited, depending on permissions.
* Launch - Logs launching of projectiles, such as tridents and arrows.
* Grab - Logs picking up of projectiles.
* Drop - Logs item drops with a view if the item has data.
* Pickup - Logs item pickups with a view if the item has data.
* AuctionList/AuctionBuy - AuctionHouse implementation, logs when items are listed and bought respectively. Includes a view of each item sold.
* BreakItem - Logs when an item entity is destroyed or despawns.
* Itemframe - Logs adding and removing items from item frames. The item view can be manually removed, given permission.
* Craft - Logs items crafted by players.
* Anvil - Logs when a player uses an anvil. The 3 items in the preview represent the items in the anvil screen from left to right.
* Enchant - Logs when a player uses an Enchanting table to enchant an item. The item preview shows the resulting item.
* Smith - Logs when a player upgrades an item to netherite. The item preview shows the resulting item.
### commands
* Bucket - Logs when a player picks up or deposits an entity from a bucket.
### commands
* Command - Logs all commands executed by a player. Can be searched using wildcards enabling very powerful lookups.
### chat
* Chat - Logs chat messages. Same format as a:command
### position
* Pos - Logs each player’s position every 3 seconds if they have moved since the previous log. Also logs pitch/yaw
* TP - Logs when a player teleports. There are two entries made for each teleportation: one for the origin location and one for the destination.

_This is the only table which logs pitch and yaw data and fractional coordinates._
### towny
* TownCreate - Logs the creation of a new town.
* TownRename - Logs when a town is renamed.
* TownDelete - Logs when a town is deleted.
* TownJoin - Logs when a player joins/leaves a town.
* TownClaim - Logs when a town claims a chunk of land.
* TownMayor - Logs changes in town mayorship.
* TownBank - Logs bank transactions of a town.
* NationCreate - Logs the creation of a nation.
* NationRename - Logs when a nation is renamed.
* NationDelete - Logs when a nation is deleted.
* NationJoin - Logs when a town joins/leaves a nation.
* NationBank - Logs bank transactions of a nation.


