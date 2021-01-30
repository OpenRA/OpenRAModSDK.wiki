The following compatibility changes have been made between release-20200503 and playtest-20210131.
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

### Directory and assembly prefixes

The special `^` and `.` path prefixes in mod.yaml have been replaced with the more descriptive `^SupportDir` and `^EngineDir` prefixes. Mod dlls are no longer stored in the mod directory, and should be referenced using the new `^BinDir` prefix. You will need to update the file paths defined in your mod.yaml to use these new values. See [#18846](https://github.com/OpenRA/OpenRA/pull/18846) for more information.


### Player Handicaps

The new player handicap feature relies on new traits to be added to all player-controllable units.
We suggest defining a new `^PlayerHandicaps` template that you inherit from your base unit definitions.
If you have customized your lobby UI you will also need to update the chrome layout.

See [#18971](https://github.com/OpenRA/OpenRA/pull/18971) for more information.

### Other UI Changes

Several changes

* Many definitions in `metrics.yaml` have been moved to `mods/common/metrics.yaml`. You will be able to delete these from your mod's metrics. See [#18633](https://github.com/OpenRA/OpenRA/pull/18633) for more information.
* The UI image definitions for dropdown button and scrollpanel widgets have changed. You will need to update your chrome.yaml definitions. See [#17663](https://github.com/OpenRA/OpenRA/pull/17663) for more information.
* The new Handicap feature requires several changes to your 
