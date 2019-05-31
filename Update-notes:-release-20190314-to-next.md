The following compatibility changes have been made between release-20180314 and [next release].
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

:warning: *This page is a work in progress for a future Mod SDK release* :warning:

## Release 20190314 to [next playtest]

### Game saves

A number of UI changes are required to support the new game save feature. See [#16411](https://github.com/OpenRA/OpenRA/pull/16411) for full details.

* New chrome files `gamesave-browser.yaml` and `gamesave-loading.yaml` define new UI elements for the savegame browser and load screen.
* New UI definitions for `logos` and `loadscreen-stripe` are defined in `chrome.yaml`.
* `ingame-menu.yaml` has been rewritten to support dynamic menus.
* New audio notifications `GameLoaded` and `GameSaved` have been added.
* A new `LOAD_BUTTON` has been added to `mainmenu.yaml`.
* A new `GameSaveViewportManager` trait has been added to the `Player` actor.

### Other UI changes

* TODO: [#16442](https://github.com/OpenRA/OpenRA/pull/16442)
* TODO: [#16592](https://github.com/OpenRA/OpenRA/pull/16592)
* TODO: [#16547](https://github.com/OpenRA/OpenRA/pull/16547)

### Manual rules adjustments
- [#16547](https://github.com/OpenRA/OpenRA/pull/16547): Add the `Selection:` trait to your `world` actor.