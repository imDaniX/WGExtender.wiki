`wgextender.admin` is the main permission for the plugin commands. For each subcommand `wgextender.admin.<subcommand>` permission is required.

- `/wgex help`: Shows a list of all available commands and basic usage.
- `/wgex reload`: Reloads the plugin settings without restarting the server.
- `/wgex search`: For players only. Finds all WorldGuard regions that overlap with your current WorldEdit selection.
- `/wgex setflag <world> <flag> <value>`: Adds a flag to every non-global region in a specific world. Example: `/wgex setflag world_nether pvp deny`
- `/wgex removeowner <player>`: Removes a player from the owner list of every region in every loaded world.
- `/wgex removemember <player>`: Removes a player from the member list of every region in every loaded world.
- `/wgex limits refresh <player> [-s]`: Updates a player's saved block count. Add `-s` to hide success or error messages.
- `/wgex limits clear [-s]`: Clears all saved block counts. Add `-s` to silence messages.