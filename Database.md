# Database

## SQLite or MySQL
By default AuxProtect stores everything in an SQLite file, `plugins/AuxProtect/database/auxprotect.db`. It needs no setup and is the right choice for most single servers.

To use MySQL or MariaDB instead, set `MySQL.use: true` and fill in the connection details in [Configuration](Configuration#mysql), then restart. Use MySQL when:
* several servers (or a Velocity proxy and its servers) should share one database, or
* your database has grown too large to be comfortable as one file.

AuxProtect creates its tables itself; the database (schema) and user must already exist, and the user needs permission to create, alter and drop tables in it. All table names start with `MySQL.table-prefix`, so several separate AuxProtect installations can share one database with different prefixes.

Switching from one to the other does not move your data. To bring it along, use [importing and exporting](#importing-and-exporting).

`Indexing: true` (the default) makes lookups much faster at the cost of more disk space.

## Upgrades
When a new version of AuxProtect uses a newer database layout, it upgrades the database by itself on the first start. This can take a while on a large database; let the server finish starting.

* **SQLite:** before an upgrade step that changes your data, AuxProtect saves a copy of the database next to it, named `auxprotect.db.pre-v<version>-<time>.bak`, and checks the copy before continuing. Copies older than `MigrationBackupRetentionDays` (30 days by default; `0` keeps them forever) are deleted on later start-ups. The copy made during the current start-up is always kept.
* **MySQL:** AuxProtect cannot back up a MySQL database for you. Take a backup (for example with `mysqldump`) before updating. Only one server can upgrade a shared database at a time: start one server with the new version first and let it finish before starting the others. A server that finds another one upgrading stops with "Another server is migrating this database". If no other server is actually running (for example after a crash during an upgrade), that message includes the SQL statement that clears the stale lock.

## Purging
Old entries can be removed by hand with `/ap purge <table | all> <time>` ([Commands](Commands#ap-purge)) or automatically with `AutoPurge` ([Configuration](Configuration#autopurge)). Automatic purges only run during start-up, at most once every `AutoPurge.periodicity`. The minimum age that can be purged is 2 weeks. The `longterm` table (IP addresses and usernames) is never purged.

On SQLite, deleting rows does not shrink the file by itself; after a purge AuxProtect compacts it (`VACUUM`) at most once every 6 days, unless `disablevacuum: true` is set.

## Backups
* `/ap backup` (console, SQLite only) copies the database to `plugins/AuxProtect/database/backups/`.
* For MySQL, use your database's own tools, such as `mysqldump`.
* An `/ap export` file is also a complete, standalone copy of a MySQL database.

## Importing and exporting
AuxProtect can copy its whole database between MySQL and SQLite:

```
/ap export <file> [-confirm]     MySQL -> SQLite file
/ap import <file> [-confirm]     SQLite file -> MySQL
```

Use it to move an existing server from SQLite to MySQL, to move back, or to copy a database to another server.

### Requirements
* MySQL must be enabled and connected (`MySQL.use: true`) for **both** commands, because the live database they copy to or from is the MySQL one.
* Both commands are console-only and need the `auxprotect.sql` permission, so they are started from the server console (Spigot and Velocity).
* The file lives in `plugins/AuxProtect/database/`. The name may only contain letters, numbers, `.`, `-` and `_`, and must start with a letter or number; `.db` is appended when the name has no dot. Path separators are rejected.
* The file's database version must be exactly the version the running plugin uses. Files written by an older AuxProtect first have to be upgraded: start AuxProtect on that file once in SQLite mode, let it upgrade, then import it once MySQL is enabled.

### Switching from MySQL to SQLite
1. On the MySQL server, run `/ap export mydb` from the console. The file ends up at `plugins/AuxProtect/database/mydb.db`. Logging is paused while it runs.
2. Stop the server and set `MySQL.use: false` in `plugins/AuxProtect/config.yml`.
3. While the server is stopped, copy the export over `plugins/AuxProtect/database/auxprotect.db` (replacing any existing `auxprotect.db`). That is the file AuxProtect uses in SQLite mode.
4. Start the server. It opens the copied database; nothing else is needed.

### Switching from SQLite to MySQL
1. Stop the server and copy `plugins/AuxProtect/database/auxprotect.db` to a new name in the same folder, for example `mydb.db`.
2. Set `MySQL.use: true` with your connection details, then start the server.
3. From the console run `/ap import mydb -confirm` (or `/ap import mydb.db -confirm`). Without `-confirm` the import refuses whenever any AuxProtect table still holds a row, and tells you the command to rerun.

### What `-confirm` does
* `export` refuses to overwrite an existing file unless `-confirm` is given; without it the existing file is left untouched.
* `import` refuses to replace a MySQL database that holds data unless `-confirm` is given, and tells you the exact command to rerun. Importing into an empty installation (tables created, no logged rows) needs no confirmation.
* An export is written to a temporary file and moved into place only after the copy succeeded, so an existing export file is never left half-written.

### What happens while a transfer runs
* Logging is paused: new entries queue in memory and are written after an export. After an import the queue is discarded, because the tables it referred to were replaced.
* Only one transfer may run at a time; a second command reports that another one is running.
* The whole copy runs in the background, so the server keeps running and lookups keep working.
* An export reads MySQL or MariaDB tables as a stream of rows, so large tables do not have to fit in memory.

### What is copied
* Every AuxProtect data table is copied, including tables added by future AuxProtect versions.
* The destination tables are created exactly as a fresh installation of the same version would create them, including indexes.
* Tables that the destination platform does not use (for example Spigot-only tables when importing on Velocity) are skipped and listed in the summary instead of failing the transfer.

### If something goes wrong
* An import replaces every AuxProtect table of the MySQL database. If it fails half way, the MySQL data is incomplete; rerun the same command with `-confirm`.
* Take a backup (`mysqldump`) before the first import. Exports are also worth keeping: they are plain SQLite files and can be opened with any SQLite tool.
* Try a transfer on a copy of your database first if you can.
