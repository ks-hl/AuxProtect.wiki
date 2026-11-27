Actions are sorted into groups. Each group is stored in its own database table (`default` is `auxprotect_main`, `spam` is `auxprotect_spam`, and so on), which is what you name in `AutoPurge` and `/ap purge`. Groups are mostly transparent to users, except when searching multiple actions at once (i.e `action:kick,session`). When doing this, only actions within the same group may be searched simultaneously. If no action is specified in a lookup, all actions in the default group will be shown.

Every action can be turned off with `Actions.<action>.Enabled: false` ([Configuration](Configuration)). Actions marked with a plugin name only log when that plugin is installed ([Installation](Installation#optional-plugin-hooks)). Actions marked _(Velocity)_ are logged by AuxProtect on a Velocity proxy; _(both)_ means on the proxy and on Spigot servers. Everything else is logged on Spigot/Paper servers.

Some actions have two states, shown in results as a pair (logged in / logged out, mounted / unmounted). In a lookup, `a:+<action>` finds only the first and `a:-<action>` only the second.

### default
* Connect _(Velocity)_ - Logs when a player connects to a backend server through the proxy. The target is the server.
* Consume - Logs when a player consumes an item. (e.g food, potions, etc.)
* Entity - Logs when boats, armor stands, minecarts, and end crystals are placed/broken.
* Explode - Logs entity explosions, such as creepers and TNT.
* Gamemode - Logs when a player changes gamemodes.
* Jobs _(Jobs Reborn)_ - Logs income/xp from jobs.
* Kick _(both)_ - Logs when a player is kicked, with the reason. On the proxy it also logs kicks from a backend server and refused logins.
* Leash - Logs players attaching and detaching leads to and from entities, as well as tethering and untethering them to fence posts.
* Lightning - Logs environmental lightning strikes.
* Money _(Vault)_ - Logs each player's balance on join, on leave, and periodically while they are online (every minute by default, `Actions.money.Interval`).
* Mount - Logs when a player mounts or unmounts an entity.
* Nametag - Logs when a player uses a nametag on an entity.
* Pay _(Essentials)_ - Logs payments between players.
* PluginLoad _(both)_ - Logs when AuxProtect loads/unloads.
* Recover - Logs when a player's inventory is recovered from a backup.
* Respawn - Logs when a player respawns after dying, at the respawn location.
* Session _(both)_ - Logs players joining and leaving. Used for `/ap playtime` lookups. On Spigot and on the proxy the target holds the player's IP address (see `Actions.session.LogIP`); the server a player joins is logged as `connect`.
* Tame - Logs when an entity is tamed by a player.

### spam
* Elytra - Logs when a player starts and stops elytra flight.
* Hotbar - Logs which hotbar slot a player has selected, on join and whenever it changes.
* Hurt - Logs every event of damage between entities, including drops.
* Inv - _(not to be confused with inventory)_ - Logs a player opening or closing an inventory. Also logs the number of items in the inventory. This is useful to find stealing from animal inventories.
* Kill - Logs all kills between entities.
* Land - Logs when a projectile lands, such as a trident or arrow. Useful for tracking down lost tridents.
* Raidspawn - Logs when a raid spawns a raider entity.
* Raidtrigger - Logs when a player triggers a raid.
* Swing - Logs a player swinging their arm, at most about 4 times a second per hand.
* Totem - Logs when a player would have died but used a totem of undying.

### longterm
These entries are kept for good: the longterm table is never purged.
* IP _(both)_ - Logs each unique IP address for a player, per UUID. Looking up a player under this action will list all IP addresses they've used to connect to the server.
* Username _(both)_ - Logs each unique username a player has had on the server. This cannot be turned off.
* TownyName _(Towny)_ - Logs each unique name of a town.

### inventory
* Anvil - Logs when a player uses an anvil. The 3 items in the preview represent the items in the anvil screen from left to right.
* AuctionList/AuctionBuy _(AuctionHouse or PlayerAuctions)_ - Logs when items are listed and bought respectively. Includes a view of each item sold.
* BreakItem - Logs when an item entity is destroyed or despawns.
* Bucket - Logs when a player picks up or deposits an entity from a bucket.
* Craft - Logs items crafted by players.
* CrateOpen/CrateReward _(ExcellentCrates)_ - Logs a player opening a crate and each reward they receive from it.
* Drop - Logs item drops with a view if the item has data.
* Enchant - Logs when a player uses an Enchanting table to enchant an item. The item preview shows the resulting item.
* Grab - Logs picking up of projectiles.
* Inventory - _(not to be confused with inv)_ - Saves each player's whole inventory on join, leave, death, periodically (every hour by default, starting at login) and when staff use `/ap saveinv`. Optionally also on world change. These are able to be viewed, recovered, and edited, depending on permissions. See [Commands](Commands#ap-inventory).
* Itemframe - Logs adding and removing items from item frames. The item view can be manually removed, given permission.
* Launch - Logs launching of projectiles, such as tridents and arrows.
* Pickup - Logs item pickups with a view if the item has data.
* Smith - Logs when a player upgrades an item at a smithing table. The item preview shows the resulting item.

### commands
* Command _(both)_ - Logs all commands executed by a player. Can be searched using wildcards enabling very powerful lookups. Commands that another plugin cancelled are not logged, so every entry is a command that actually ran.

### chat
* Chat _(both)_ - Logs chat messages. The message is searchable with `data:`.

### position
* Pos - Logs each player's position every 3 seconds (`Actions.pos.Interval`) if they have moved since the previous log. Also logs pitch/yaw.
* TP - Logs when a player teleports. There are two entries made for each teleportation: one for the origin location and one for the destination.

_This is the only table which logs pitch and yaw data and fractional coordinates._

### transactions
* Shop_CS _(ChestShop)_ - Logs ChestShop purchases and sales.
* Shop_SGP _(ShopGUIPlus)_ - Logs ShopGUIPlus purchases and sales.
* Shop_ESG _(EconomyShopGUI)_ - Logs EconomyShopGUI purchases and sales.

Use `#count` to total the money involved, and `#only-user2` to match only the other party of a transaction.

### towny
All of these need Towny.
* TownCreate - Logs the creation of a new town.
* TownRename - Logs when a town is renamed.
* TownDelete - Logs when a town is deleted.
* TownJoin - Logs when a player joins/leaves a town.
* TownClaim - Logs when a town claims a chunk of land.
* TownMayor - Logs changes in town mayorship.
* TownBank - Logs bank transactions of a town.
* TownBalance - Logs a town's bank balance when it changes.
* NationCreate - Logs the creation of a nation.
* NationRename - Logs when a nation is renamed.
* NationDelete - Logs when a nation is deleted.
* NationJoin - Logs when a town joins/leaves a nation.
* NationBank - Logs bank transactions of a nation.
* NationBalance - Logs a nation's bank balance when it changes.

### api
Actions added by other plugins through the [Developer API](Developer-API) are stored here.
