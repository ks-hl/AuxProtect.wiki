AuxProtect declares no default permissions: only operators can use it until you grant nodes with your permissions plugin.

|Node|Description|
|-|-|
|auxprotect.lookup|Allows a player to perform lookups and use `/ap time`. This node by itself will not allow any actions to be searched.
|auxprotect.lookup.action.\<action\>|Grants permission to use the specified action, or use an asterisk for all actions. (See [Actions](Actions)) A lookup without an action needs this for every action in the `default` group.
|auxprotect.lookup.action.session.ip|Allows a player to view IP information in a:session. <br>_Note: If you are denying this permission node, ensure you also deny `auxprotect.lookup.action.ip` entirely._
|auxprotect.lookup.group|Allows the `group:` lookup parameter.
|auxprotect.lookup.playtime|Allows use of `/ap playtime` and `#playtime`.
|auxprotect.lookup.money|Allows use of `/ap money` and `#money`.
|auxprotect.tp|Ability to teleport to entries by clicking the coordinates. This should usually be given to all players with `/ap lookup`.
|auxprotect.help|`/ap help`
|auxprotect.inv|Allows the player to view items and inventories in a read-only screen, and to use `/ap inventory`. No risk of duplication by itself.
|auxprotect.inv.recover|Allows the player to recover a player's inventory, and to cancel an unclaimed recovery with `/claiminv <player>`.
|auxprotect.inv.notify|Notifies the player when any inventory is recovered.
|auxprotect.inv.save|Allows the player to create a save of another player's inventory with `/ap saveinv`.
|auxprotect.inv.save.all|Access to `/ap saveinv *`.
|auxprotect.inv.edit|Allows the player to remove items from an item preview as though it were a chest. This can be used to duplicate items fairly easily, use caution when granting this.

`/claiminv` itself needs no permission: any player can claim an inventory that was recovered for them.

### Admin Permissions
DANGER ZONE
|Node|Description|
|-|-|
|auxprotect.admin|Notified of updates, `/ap reload`, `/ap debug`, `/ap stats`, the ability to specify `db:<table>` in a lookup, and the `/ap sql` console commands.
|auxprotect.purge|Ability to perform database purges with `/ap purge`. This should probably only be possessed by the server owner.
|auxprotect.sql|Console commands that copy or replace the database: `/ap backup`, `/ap export` and `/ap import`.
