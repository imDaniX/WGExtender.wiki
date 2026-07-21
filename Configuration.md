> [!NOTE]
> For per-group options to work, LuckPerms users might need to set `vault-group-use-displaynames` to `false`.

You can find [the default configuration](https://github.com/imDaniX/WGExtender/blob/master/src/main/resources/config.yml) in this repository in the `resources` folder.

### `claim`
- `vertexpand`: Auto-expand claim selection from world top to bottom. Do note that the limits checks are performed after the expansion.
- `blocklimits.enabled`: Enforce block limits per region.
- `blocklimits.limits`: Max region block count per group. Do note that the limit in **WorldGuard**'s `config.yml` should be higher than specified here. Example:
```yaml
limits:
  default: 50000
  vip: 100000
```
- `blocklimits.minimal.volume`: Minimal volume (width\*height\*length).
- `blocklimits.minimal.horizontal`: Minimal width or length.
- `blocklimits.minimal.vertical`: Minimal height.
- `hijack-handler`: Whether WGExtender should fully handle the `/rg claim` claim process. Limits will get processed either way. Practically, it just allows messages customization. **WARNING**: The behavior might get inconsistent with WorldGuard in the future.

### `regionprotect`
- `flow.lava`, `flow.water`, `flow.other`: Block liquid flow across region borders.
- `fire.spread.toregion`: Block fire spreading into a region from outside.
- `fire.spread.inregion`: Block fire spread within a region.
- `fire.burn`: Prevent fire from destroying blocks.
- `explosion.block`: Prevent explosions from destroying blocks.
- `explosion.entity`: Prevent explosion damage to entities.
- `explosion.source-detection`: Section for player source detection - if source was a member of a region, protection is disabled.
  - `creeper-target`: Enable player source detection for creeper explosions.
  - `tnt-prime`: Enable player source detection for TNT explosions.
  - `end-crystal-damager`: Enable player source detection for end crystal explosions.

### `autoflags`
- `enabled`: Auto-apply defined flags to new regions.
- `show-messages`: Show vanilla WorldGuard messages when setting flags.
- `flags`: WorldGuard flag names and values. Example:
```yaml
flags:
  pvp: deny
```

### `restrictcommands`
- `enabled`: Block certain commands and their aliases inside any WorldGuard region for players who do not have access to that region.
- `commands`: Commands to block. Example:
```yaml
commands:
  - sethome
  - setwarp
```
- `aliased-search`: Match commands by their aliases, e.g. `tp` also matches `teleport`.
- `prefixed-search`: Match commands that are a prefix of the input, split by spaces, e.g. `home bed` matches `home bed here`.
- `recheck-ticks`: How often to recheck the commands list, in ticks.

### `extendedwewand`
Handle the item given by the `//wand` command. The wand is deleted when dropped.

### `misc`
- `pvpmode`: Default PvP behavior for regions without an explicit flag: `allow`, `deny`, or `default` (WorldGuard behavior).
- `old-pvp-flags`: Enables the usage of legacy 1.8 PvP flags. **WARNING**: Deprecated - may have issues or inconsistencies.

### `messages`
- `serializer`: Format parser for messages. Possible values:
  - `LEGACY` (`&c` or `§c`)
  - `LEGACY_AMPERSAND` (`&c`)
  - `LEGACY_SECTION` (`§c`)
  - `MINIMESSAGE` (`<red>`)
- `locale`: Localization to load messages from. Supported locales: `en`, `ru`. Messages are loaded from `messages/messages_<locale>.yml` files.

### `updater`
- `enabled`: Automatic background update checking through Modrinth.
- `check-interval`: Interval between automatic update checks, in seconds.
- `notify.on-join`: Notify admins (`wgextender.admin` permission) when they join if an update is available.
- `notify.on-interval`: Notify admins periodically (every `check-interval`) if an update is available.
- `allow-staging`: Include beta and alpha versions/snapshots when checking for updates.
- `url-base`: Base URL of the Modrinth API to query for updates.
- `log-failures`: Log failed fetches into the console. While it's generally not recommended to disable, the exceptions on unstable connections might be very annoying.