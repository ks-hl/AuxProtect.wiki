# Developer API

Other plugins can log their own actions in AuxProtect. Those entries are stored in the `api` table and can be looked up like any other action.

## Adding the dependency
AuxProtect is published through JitPack. Use `provided` (Maven) or `compileOnly` (Gradle) scope, since AuxProtect is installed on the server, and add `AuxProtect` to `softdepend` (or `depend`) in your `plugin.yml`.

### Maven
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.Heliosares</groupId>
    <artifactId>AuxProtect</artifactId>
    <version>1.3.1</version>
    <scope>provided</scope>
</dependency>
```
### Gradle
```groovy
maven { url 'https://jitpack.io' }

compileOnly 'com.github.Heliosares:AuxProtect:1.3.1'
```

## Creating an action
Create each action once; after that AuxProtect loads it on every start-up. Check whether it already exists with `EntryAction.getAction(key)` first. Actions cannot be deleted, so choose keys carefully.

```java
EntryAction action = EntryAction.getAction("myplugin_reward");
if (action == null) {
    // plugin name, lookup key, text for the negative state, text for the positive state (or null)
    action = AuxProtectAPI.createAction("MyPlugin", "myplugin_reward", "received reward", null);
}
```

Pass a positive-state text as the last argument to make a two-state action (like `session`'s logged in / logged out). `createAction` throws `AlreadyExistsException` if the key is taken, and can throw `SQLException` or `BusyException` if the database is unavailable.

## Logging an entry
The user and target are labels. On Spigot, `AuxProtectSpigot.getLabel(Object)` turns a player, entity, UUID or other object into the label AuxProtect uses.

```java
// user, action, state, target, data
AuxProtectAPI.add(new DbEntry(AuxProtectSpigot.getLabel(player), action, false, "diamond", "from daily crate"));
```

Use `SpigotDbEntry` to include a location:
```java
AuxProtectAPI.add(new SpigotDbEntry(AuxProtectSpigot.getLabel(player), action, false, player.getLocation(), "diamond", "from daily crate"));
```

Entries are queued and written in the background, so `add` is safe to call from the main thread.

## Listening for entries
`AuxProtectAPI.addEntryListener(Consumer<DbEntry>)` is called for every entry AuxProtect logs; remove it with `removeEntryListener`.

## Lookups
`AuxProtectAPI.getLookupManager()` gives access to the same lookups as `/ap lookup`.
