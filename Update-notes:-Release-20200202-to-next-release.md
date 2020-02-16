The following compatibility changes have been made between the upcoming hotfix release and the release after that.
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

## Hotfix release to next release

### Moved SupportedFormats from chrome yaml to mod.yaml
Custom assets browser chrome logic defining `SupportedFormats` needs to be adapted.
`SupportedFormats` was renamed to `SupportedExtensions` and moved to the `AssetBrowser` section in `mod.yaml`. 
[[#17539](https://github.com/OpenRA/OpenRA/pull/17539/files#diff-f8621d0f460d8f6a742ef0da790e7af6)]

### UI Changes
* Added a new `CycleHarvestersHotkeyLogic` key handler. [[#17482](https://github.com/OpenRA/OpenRA/pull/17482/files#diff-c8661107d525a6aec4226bca095660f0)]
* There is a new `ButtonTextContrastRadius` setting for `metrics.yaml`. [[#17511](https://github.com/OpenRA/OpenRA/pull/17511/)]
* Removed UPnP specific color definitions from metrics. [[#17633](https://github.com/OpenRA/OpenRA/pull/17633)]

### Hotkey Changes
* Added a hotkey to cycle harvesters. [[#17482](https://github.com/OpenRA/OpenRA/pull/17482/files#diff-6f917ae0665217f67555ee15ede68f76)]
* Changed the glyph for the in-game chat close button. [[#17611](https://github.com/OpenRA/OpenRA/pull/17611/files)]

### TODO:
* https://github.com/OpenRA/OpenRA/pull/17509