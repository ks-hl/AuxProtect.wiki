# Commands

The main command is `/ap` (also `/auxprotect` and `/aux`). On a Velocity proxy it is `/apv` (also `/apb` and `/auxprotectvelocity`), with the same lookup syntax. `/ap help [command]` lists what you have access to in game.

|Command|Permission|Where|
|-|-|-|
|[`/ap lookup <parameters>`](#ap-lookup)|`auxprotect.lookup`|Anywhere|
|[`/ap inventory <player> [time]`](#ap-inventory)|`auxprotect.inv`|Player|
|[`/ap saveinv <player>`](#ap-saveinv)|`auxprotect.inv.save`|Anywhere|
|[`/claiminv [player]`](#claiminv)|none / `auxprotect.inv.recover`|Player / anywhere|
|[`/ap playtime <player> [time]`](#ap-playtime)|`auxprotect.lookup.playtime`|Anywhere|
|[`/ap money <player>`](#ap-money)|`auxprotect.lookup.money`|Player|
|[`/ap time [time]`](#ap-time)|`auxprotect.lookup`|Anywhere|
|[`/ap tp`](#ap-tp)|`auxprotect.tp`|Player|
|[`/ap help [command]`](#ap-help)|`auxprotect.help`|Anywhere|
|[`/ap info`](#ap-info)|none|Anywhere|
|[`/ap reload`](#ap-reload)|`auxprotect.admin`|Anywhere|
|[`/ap debug [level]`](#ap-debug)|`auxprotect.admin`|Anywhere|
|[`/ap stats`](#ap-stats)|`auxprotect.admin`|Anywhere|
|[`/ap purge <table \| all> <time>`](#ap-purge)|`auxprotect.purge`|Anywhere|
|[`/ap backup`](#ap-backup)|`auxprotect.sql`|Console|
|[`/ap export` / `/ap import`](#ap-export-and-ap-import)|`auxprotect.sql`|Console|
|[`/ap sql`](#ap-sql)|`auxprotect.admin`|Console|

# /ap lookup
![](https://i.imgur.com/G1wZs95.png)
## Syntax
`/ap lookup <parameters>` or `/ap l <parameters>` (see below for parameters)
* Examples:
  * Look up all IP addresses Heliosares has used
    * `/ap l user:Heliosares action:ip`
  * Look up all `hurt` actions Heliosares has performed in the last 10 minutes within 30 blocks:
    * `/ap l user:Heliosares action:hurt time:10m radius:30`
  * View all logged inventories for Heliosares between 10 and 20 minutes ago:
    * `/ap l user:Heliosares action:inventory time:10m-20m`
  * Everything Heliosares bought or sold in a ChestShop in the last day:
    * `/ap l u:Heliosares a:shop_cs t:1d`

If no `action` is given, the lookup searches every action in the `default` group (see [Actions](Actions)). This needs permission for every action in that group.

## Parameters
Most parameters have a short form, shown in brackets.

|Parameter|Can be negated|Description|Example|
|---------|--------------|----------|-------|
|Time (`t`)|No|Used to restrict the time of a lookup. You can also specify ranges here using a `-`. See [Time format](#time-format).|`time:1d-2d`|
|Before/After|No|To narrow down a time window. Does the same thing as a time range above, but you can specify just one or the other.|`before:1d after:2d`|
|User (`u`)|Yes|The entity or player who caused the event. Multiple users can be separated by a `,`.|`user:Heliosares,#creeper`|
|Action (`a`)|No|Search by action. You can search several actions at once, but they must be from the same group (see [Actions](Actions)). For actions that have two states, `+` or `-` selects only one of them: `a:+session` is only logins, `a:-session` only logouts.|`action:kick,session`|
|Target|Yes|Typically used to specify either a target entity/player or a target item. Some actions use it for other things, such as `a:ip` for the IP address or `a:username` for the username. You can use `*` as a wildcard. Commas separate multiple targets, so escape a literal comma with `\`.|Any target starting with 'Helios': `target:Helios*`. Any target starting with 'Helios,': `target:Helios\,*`|
|Data|Yes|Search by the extra data on the end of the entry. This uses the same syntax as `target:`.|`data:*diamond*`|
|Radius (`r`)|Yes|Limits the lookup to a box around you. Radius 0 is 1x1, radius 1 is 3x3, and so on. Negate a radius to look only outside it, and combine them: `radius:5,!2` is within 5 blocks but not within 2. Players only. See also `#radius-horizontal-only`.|`radius:10`|
|World (`w`)|Yes|Restrict a lookup to a specific world or group of worlds.|`world:world_nether`|
|Group (`g`)|No|Combines results that are within this many blocks of each other into one clickable line. Needs `auxprotect.lookup.group`.|`group:5`|
|Db|No|Search a specific table directly, by its name. Admins only (`auxprotect.admin`).|`db:auxprotect_spam`|

Negate a parameter by putting `!` in front of its value, for example `user:!Heliosares` or `world:!world_nether`.

Lookups return at most 500,000 entries; narrow the lookup if you hit this limit.

## Time format
Times are a number followed by a unit: `w` weeks, `d` days, `h` hours, `m` minutes, `s` seconds. Units can be combined: `1h30m`. A number with no unit is milliseconds.

* `time:2h` - the last two hours.
* `time:1d-2d` - between one and two days ago.
* `before:1d after:3d` - the same kind of window, set one end at a time.
* A number followed by `e` is an exact moment as a Unix timestamp in milliseconds, as shown when you click an entry's time: `before:1795100824978e`.

`/ap time` converts between these forms.

## Flags
Flags start with `#` and can go anywhere in the lookup. `_` and `-` mean the same thing in a flag name.
* **#count** - Counts the number of entries in the lookup. Certain actions have special functionality:
  * shop actions, auctionbuy - Totals the net money involved.
  * drop, pickup - Totals the number of items involved. (Not just the number of entries)
* **#count-only** - A more rudimentary version of #count. This only counts the number of rows and is not limited to 500,000 entries like all other lookups.
* **#hide-coords** - Hides coordinates from the lookup results.
* **#hide-data** - Hides the extra data from the lookup results.
* **#playtime** - Displays a graphic representation of a player's playtime. This flag is used by `/ap playtime`. Needs `auxprotect.lookup.playtime`.
* **#combine-user-target** - Adds everything from the 'user' to the 'target' and vice versa. Useful for searching `a:hurt` between two players.
* **#money** - Gives the executor a map with a graph of a player's money. This flag is used by `/ap money`, it is best to let `/ap money` handle it. Needs `auxprotect.lookup.money`.
* **#radius-horizontal-only** - By default AuxProtect searches within a cube of the specified radius in all directions. This flag makes the radius only apply to X and Z, matching any Y value in that column.
* **#only-user2** - Shop transactions only: match `user:` only against the other party of the transaction.

## Pages
Results are shown in pages. After a lookup:
* `/ap l next`, `/ap l prev`, `/ap l first`, `/ap l last` - move between pages (you can also click the arrows under the results).
* `/ap l <page>` - jump to a page.
* `/ap l <page>:<per page>` - jump to a page and change how many results each page shows (up to 100).

# /ap inventory
`/ap inventory <player> [time]`

A shortcut for `/ap l user:<player> action:inventory time:[time]`. Shows the player's saved inventories over the time given, or the last 2 weeks if no time is given. Click an entry to view it; with permission you can recover it from there (see [Inventory recovery](#inventory-recovery)).

If `Actions.inventory.Diff-Interval` is enabled ([Configuration](Configuration)), `/ap inventory <player> @<time>` rebuilds the player's inventory as it was at that moment, for example `/ap inventory Heliosares @2h` or `/ap inventory Heliosares @1795100824978e`.

## Inventory recovery
When viewing a saved inventory, staff with `auxprotect.inv.recover` can:
* **Recover Inventory** - gives the player a prompt to claim the items with `/claiminv`, like opening a chest. Nothing they currently have is overwritten. This may duplicate items if they weren't actually lost.
* **Force Recover Inventory** (double click) - overwrites the player's current inventory and XP with the saved one. The player must be online.

Staff with `auxprotect.inv.notify` are told whenever an inventory is recovered, and every recovery is logged as `recover`.

# /ap saveinv
`/ap saveinv <player>`

Manually saves a player's inventory. It is logged as `action:inventory target:manual`. `/ap saveinv *` saves everyone online and needs `auxprotect.inv.save.all`. Each player can only be saved once every 10 seconds, except by admins.

# /claiminv
`/claiminv`

Used by players to claim an inventory that staff recovered for them.

`/claiminv <player>`

With `auxprotect.inv.recover`, cancels a recovered inventory that the player has not claimed yet, in case a mistake was made.

# /ap playtime
`/ap playtime <player> [time]`

Shows a graphical representation of a player's playtime, over the last 2 weeks by default and up to 60 days. Useful for determining player activity. Each row is a day, each cell is an hour. The amount of online time within that hour determines the color of the cell. Playtime for that day is totaled on the right.

![](https://i.imgur.com/1SWs2sX.png)

# /ap money
`/ap money <player>`

Shows a graphical representation of a player's money history using a map. Needs Vault. (EXPERIMENTAL)

![](https://i.imgur.com/29BCwz5.png)

# /ap time
`/ap time [time]`

Converts times for lookups. With no argument it shows the current server time. With a time such as `2h` it shows the moment 2 hours ago (`+2h` for 2 hours from now), and with an exact timestamp such as `1795100824978e` it shows when that was. Each line can be clicked to copy it.

# /ap tp
Used when you click the coordinates of an entry; you don't normally type it. Needs `auxprotect.tp`.

# /ap help
`/ap help [command]` shows the commands you can use, or more detail on one of them.

# /ap info
Shows the AuxProtect credits, and the version to admins.

# /ap reload
Reloads `config.yml` and the language file. Database settings need a full restart.

# /ap debug
`/ap debug [level]`

Turns debug logging on or off, or sets the level from 0 (off) to 5 (most detail).

# /ap stats
Shows statistics about the plugin and the database. `/ap dump` is the same command with options for sharing when reporting a bug: `/ap dump simple`, `/ap dump chat` or `/ap dump config`. The config dump can include your database password, so check it before sharing it.

# /ap purge
`/ap purge <table | all> <time>`

Deletes entries older than `<time>` from one table, or from every table with `all`. The minimum is 2 weeks (`2w`). Tables are named as in `config.yml` (`auxprotect_spam`, `auxprotect_inventory`, ...; tab completion lists them). The `longterm` table cannot be purged. On SQLite the file is compacted afterwards (at most once every 6 days).

To purge automatically, see `AutoPurge` in [Configuration](Configuration) and [Database - Purging](Database#purging).

# /ap backup
Console only, SQLite only. Copies the database to `plugins/AuxProtect/database/backups/`.

# /ap export and /ap import
`/ap export <file> [-confirm]` and `/ap import <file> [-confirm]`

Console only. Copy the whole database from MySQL to an SQLite file, or from an SQLite file into MySQL. See [Database - Importing and exporting](Database#importing-and-exporting).

# /ap sql
`/ap sql <statement>`, `/ap sqli <statement>`, `/ap sqlu <statement>`

Console only, and only when `ConsoleSQLCommands: true` is set in the config. Runs raw SQL against the AuxProtect database. These can destroy data; only use them if you know exactly what the statement does.
