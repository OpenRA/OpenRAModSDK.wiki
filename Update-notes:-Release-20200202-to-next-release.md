The following compatibility changes have been made between release-20200202 and the upcoming playtest/release.
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

### UI Changes

Significant changes to the UI artwork and chrome yaml have been made, primarily to support the new UI scale option. If your mod inherits the UI (including `chrome.yaml`) from one of the base mods you will need to compare your `mod.yaml` with the base mod and potentially change the following:
* The `LoadScreen` definition now includes `Image2x` and `Image3x` to specify higher resolution artwork. [[#17581](https://github.com/OpenRA/OpenRA/pull/17581)]
* The new `mainmenu-prompts.yaml` file should be referenced in `ChromeLayout`. [[#17622](https://github.com/OpenRA/OpenRA/pull/17622)]

If you define your own `chrome.yaml` with UI artwork definitions, major changes are required. The file format has been overhauled, and will be automatically updated when you run the mod updater. After updating, you will need to manually adjust your artwork and the chrome regions as described in [#17494](https://github.com/OpenRA/OpenRA/pull/17494) to avoid rendering glitches. The new `--debug-chrome-regions` utility command can be used to visualize the region mappings (see [#17489](https://github.com/OpenRA/OpenRA/pull/17489#issuecomment-568200824) for more details). New `Image2x` and `Image3x` definitions should be added to specify higher resolution artwork where appropriate.

If your mod defines its own sidebar or observer UI you will need to adapt the changes from [#16709](https://github.com/OpenRA/OpenRA/pull/16709), [#17696](https://github.com/OpenRA/OpenRA/pull/17696), [#17490](https://github.com/OpenRA/OpenRA/pull/17490) to your `chrome/ingame*.yaml` files.

If your mod does not include chrome layout directly from the `common|chrome` or `cnc|chrome` directories (which we *strongly* recommend) you will need to review the change history for [cnc/chrome](https://github.com/OpenRA/OpenRA/commits/bleed/mods/cnc/chrome) and [common/chrome](https://github.com/OpenRA/OpenRA/commits/bleed/mods/common/chrome) between 2019-12-11 and 2020-02-22 and update your definitions as appropriate.

If your mod does not include the chrome metrics directly from `common|metrics.yaml` you will need to review [#17511](https://github.com/OpenRA/OpenRA/pull/17511), [#17586](https://github.com/OpenRA/OpenRA/pull/17586), [#17633](https://github.com/OpenRA/OpenRA/pull/17633) and update your definitions as appropriate.

If your mod does not include hotkey definitions directly from `common|hotkeys/*.yaml` you will need to review [#17424](https://github.com/OpenRA/OpenRA/pull/17424), [#17482](https://github.com/OpenRA/OpenRA/pull/17482), [#16709](https://github.com/OpenRA/OpenRA/pull/16709), [#17490](https://github.com/OpenRA/OpenRA/pull/17490)] and update your definitions as appropriate.

### Moved SupportedFormats from chrome yaml to mod.yaml
Custom assets browser chrome logic defining `SupportedFormats` needs to be adapted.
`SupportedFormats` was renamed to `SupportedExtensions` and moved to the `AssetBrowser` section in `mod.yaml`. 
[[#17539](https://github.com/OpenRA/OpenRA/pull/17539/files#diff-f8621d0f460d8f6a742ef0da790e7af6)]

### Rule changes:
* New `EditorCursorLayer` and `EditorActionManager` traits should be added to the `EditorWorld` actor definition. [[#17509](https://github.com/OpenRA/OpenRA/pull/17509), [#16772](https://github.com/OpenRA/OpenRA/pull/16772)]
* A new `PlayerRadarTerrain` trait should be added to the `Player` actor definition. [[#17076](https://github.com/OpenRA/OpenRA/pull/17076)]