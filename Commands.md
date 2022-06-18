### Work in progress

### /ap lookup
Action - Search by action. You can group actions in a single lookup, but the actions you group must be from the same action group (See [Actions](https://docs.google.com/document/d/1GzWYQtZlWUvMlE3TbFmR_e0WK0ARpa6P3qNFQZ59Gyg/edit#bookmark=id.2kcyk0hwcn49))
Radius - Limits lookup to a box, extending the entire height of the map, with a specified radius from the player. Radius of 0 is a 1x1, Radius of 1 is a 3x3, and so on. Can be negated to lookup only outside of a radius.
Target - Typically used to specifying either a target entity/player or a target item. This is not exclusive to that use, some actions use it for other things, such as a:IP or a:Alert. Can be negated.
Time - Used to restrict the time of a lookup. 
Before/After - To narrow down a time window.
User - Similar to Target, but used more exclusively for the entity or player who caused the event. Can be negated and/or grouped.
World - Restrict a lookup to a specific world or group of worlds.
### /ap playtime
Shows a graphical representation of a player’s playtime over the last 14 days. Useful for determining activity.
### /ap purge
This command is only for admins, this is how the old data is removed from the database. The config has an option to perform automatic purges each time the plugin is loaded, so the data will be kept exactly to the intended time limit.
### /claiminv
Used by players to claim their recovered inventories when restored by staff. It can also be used to revoke a restored inventory before claimed, in the event a mistake is made. (/claiminv <name>)