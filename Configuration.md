# Configuration

AuxProtect's settings live in `plugins/AuxProtect/config.yml`. Most changes take effect with `/ap reload`; database settings (`MySQL`, `Indexing`) and `AutoPurge` need a restart.

Times written as intervals (`Interval`, `Diff-Interval`) are in **milliseconds**: `60000` is one minute. Times in `AutoPurge` use the lookup format (`180d`, `2w`).

## General

|Key|Default|Description|
|-|-|-|
|`lang`|`en-us`|Language file to use, from `plugins/AuxProtect/lang/`. Included: `en-us`, `de-de`, `es-es`, `fr-fr`, `ja-jp`, `pt-br`, `pt-pt`, `ru-ru`, `zh-cn`.|
|`OverrideCommands`|`false`|Makes AuxProtect run `/ap`, `/auxprotect` and `/claiminv` itself, before any other plugin can handle them. Only turn this on if another plugin is taking those commands.|
|`SanitizeUnicode`|`false`|Strips unusual characters before they are written. Only needed if you see errors like `Incorrect string value: '\xE1\x83\xA0' for column 'data'` on MySQL.|
|`Indexing`|`true`|Builds database indexes that make lookups much faster, at the cost of more disk space (roughly 50% more).|
|`checkforupdates`|`true`|Check Spigot for new versions and tell admins in game.|
|`MigrationBackupRetentionDays`|`30`|SQLite only. How many days to keep the backups AuxProtect takes before upgrading the database. `0` keeps them forever. See [Database - Upgrades](Database#upgrades).|

## MySQL

|Key|Default|Description|
|-|-|-|
|`MySQL.use`|`false`|Store data in MySQL or MariaDB instead of the built-in SQLite file.|
|`MySQL.host`, `MySQL.port`|`localhost`, `3306`|Database server.|
|`MySQL.database`|`database`|Database (schema) name.|
|`MySQL.username`, `MySQL.password`||Login.|
|`MySQL.table-prefix`|`''`|Prefix added to every AuxProtect table name. Changing it later makes AuxProtect use a new, empty set of tables, so your old data seems to disappear. MySQL only.|

Switching between SQLite and MySQL does not move your data by itself; use `/ap export` and `/ap import` ([Database - Importing and exporting](Database#importing-and-exporting)).

## AutoPurge

Deletes old entries automatically. Purges only run while the plugin starts up.

|Key|Default|Description|
|-|-|-|
|`AutoPurge.Enabled`|`false`|Turn automatic purging on.|
|`AutoPurge.default`|`180d`|How long entries are kept. Minimum `2w`.|
|`AutoPurge.periodicity`|`3d`|Minimum time between purges. A start-up sooner than this after the last purge skips it.|
|`AutoPurge.Table.<table>`|`default`|Per table: `default` uses `AutoPurge.default`, `off` never purges that table, or a time such as `30d` overrides it. See [Actions](Actions) for which actions are in which table.|

The `longterm` table (IP addresses and usernames) is never purged.

## Actions

Every action has its own section under `Actions`, added by the plugin the first time it runs. Each one accepts:

|Key|Default|Description|
|-|-|-|
|`Actions.<action>.Enabled`|`true`|Turning an action off stops it being logged **and** stops it being looked up. Existing entries stay in the database until they are purged.|

Some actions have extra settings:

|Key|Default|Description|
|-|-|-|
|`Actions.money.Interval`|`60000`|How often each online player's balance is logged.|
|`Actions.pos.Interval`|`3000`|How often each player's position is logged. A position is only written if the player moved since the last one.|
|`Actions.inventory.Interval`|`3600000`|How often each online player's inventory is saved (default hourly). Saves on join, quit and death always happen.|
|`Actions.inventory.WorldChange`|`false`|Also save the inventory when a player changes worlds and their inventory changed. Useful for worlds with separate inventories, such as a creative world.|
|`Actions.inventory.Diff-Interval`|`0`|**Experimental.** When above 0, AuxProtect also records inventory changes this often, so an inventory can be rebuilt for any moment with `/ap inventory <player> @<time>`. Uses a lot more disk space; not recommended for medium or large servers.|
|`Actions.inventory.LowestPriority`|`false`|Use this if death inventories show up empty. That usually means another plugin (for example a death chest plugin) clears the inventory before AuxProtect sees it.|
|`Actions.session.LogIP`|`true`|Store the player's IP address with each `session` entry.|

## Advanced options (not in the default file)

You can add these keys yourself. Leave them out unless you need them.

|Key|Default|Description|
|-|-|-|
|`debug`|`0`|Debug logging level, 0 to 5. Usually set with `/ap debug` instead.|
|`ConsoleSQLCommands`|`false`|Enables the console-only `/ap sql` commands. These run raw SQL against your database; only enable them if you know what you are doing.|
|`SkipRowCount`|`false`|Skip counting rows at start-up. Can speed up start-up on very large databases; `/ap stats` row counts are then unavailable.|
|`disablevacuum`|`false`|SQLite only. Stops AuxProtect from running `VACUUM` (which shrinks the file) after purges.|
