The following compatibility changes have been made between playtest-20190106 and (next playtest).
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

### Mission browser group definitions

The named categories in the singleplayer mission browsers now only list maps that are shipped directly with the mod (custom missions will be listed in the "Missions" category), and are now listed using the oramap/directory name instead of a file path (e.g. `nod01` instead of `./mods/cnc/maps/nod01`).

If your mod defines missions, you will need to manually update the mission paths to restore the groupings.

See [#16041](https://github.com/OpenRA/OpenRA/pull/16041) for more details.