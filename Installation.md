# Installation

## Requirements
* **Java 17 or newer.** (Your Minecraft version may need a newer Java on its own; AuxProtect runs on whatever your server runs, from 17 up.)
* **Spigot or Paper 1.18 or newer**, including the current releases. Forks of Paper (Purpur, etc.) work the same way.
* **Velocity** (optional) - AuxProtect also runs on a Velocity proxy, where it logs network-wide events. See [Velocity](#velocity) below.

No other plugins are required.

## Installing
1. Download the jar from [Spigot](https://www.spigotmc.org/resources/auxprotect.99147) and put it in your `plugins` folder.
2. Start the server once. AuxProtect creates `plugins/AuxProtect/config.yml`, a `lang` folder and its SQLite database at `plugins/AuxProtect/database/auxprotect.db`.
3. Review the [Configuration](Configuration), then restart (or run `/ap reload` for config-only changes).
4. Give your staff the [Permissions](Permissions) they need. AuxProtect declares no default permissions, so nobody but operators can use it until you grant them.

By default everything is stored in SQLite and nothing needs setting up. To use MySQL or MariaDB instead, see [Database](Database).

## Updating
Replace the jar and restart. If the new version uses a newer database layout, AuxProtect upgrades the database by itself on the first start; for SQLite it takes a backup first. See [Database - Upgrades](Database#upgrades).

## Optional plugin hooks
AuxProtect hooks into these plugins when they are installed. Actions that need a plugin are turned off automatically when it is missing.

|Plugin|What it adds|
|-|-|
|Vault|Player balances for `money` and `/ap money` (needs an economy plugin)|
|Essentials|`pay` - payments between players|
|Jobs Reborn|`jobs` - job income and XP|
|ChestShop|`shop_cs` - ChestShop purchases and sales|
|ShopGUIPlus|`shop_sgp` - ShopGUIPlus purchases and sales|
|EconomyShopGUI (and Premium)|`shop_esg` - EconomyShopGUI purchases and sales|
|AuctionHouse, PlayerAuctions|`auctionlist` and `auctionbuy`|
|ExcellentCrates|`crateopen` and `cratereward`|
|Towny|The whole `towny` group of actions and `townyname`|

See [Actions](Actions) for what each action logs.

## Velocity
Put the same jar in the proxy's `plugins` folder. On Velocity, AuxProtect logs sessions (with the player's IP address), the server a player connects to (`connect`), kicks, chat and commands. Its command is `/apv` (also `/apb` and `/auxprotectvelocity`) instead of `/ap`.

If you also run AuxProtect on the backend servers and want them to share data, point them all at the same MySQL database. The proxy only creates and uses the tables it needs.

## bStats and update checks
* AuxProtect sends anonymous usage statistics to [bStats](https://bstats.org/plugin/bukkit/AuxProtect/14232) on Spigot. You can turn this off for all plugins in `plugins/bStats/config.yml`.
* With `checkforupdates: true` (the default), AuxProtect checks Spigot for a new version once an hour and tells admins (`auxprotect.admin`) in game.
