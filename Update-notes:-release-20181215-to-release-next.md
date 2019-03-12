The following compatibility changes have been made between release-20181215 and playtest-20190106.
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

| :warning: Warning :warning: |
| :---------------------: |
|  The content of this page is incomplete. The following PRs contain changes that should be mentioned on this page - please review these and update your mod as required. |

## Release 20181215 to Playtest 20190106

### Manual chrome yaml adjustments

- [#15595](https://github.com/OpenRA/OpenRA/pull/15595): Review this [diff](https://github.com/OpenRA/OpenRA/pull/15595/files#diff-1756099646b548b8f0ff81da2128e71a). The child `Label@LABEL_CHATTYPE` of `TextField@CHAT_TEXTFIELD` in `lobby.yaml` was replaced by an own `Button@CHAT_MODE`.
- [#15652](https://github.com/OpenRA/OpenRA/pull/15652): See this [diff](https://github.com/OpenRA/OpenRA/pull/15652/files#diff-9eb81b6463a666ad692c71f5eaa4181a). `Palettes:` was removed from `cursors.yaml`. The palette you want to use for cursors needs to define `CursorPalette: true`.
- [#15669](https://github.com/OpenRA/OpenRA/pull/15669): Add the `TerrainRenderer:` trait to your `world` actor.
- [#15676](https://github.com/OpenRA/OpenRA/pull/15676): Gate actors need to grant a condition from `WithMakeAnimation` to disable gate opening/closing during build-up. (See the [diff](https://github.com/OpenRA/OpenRA/pull/15676/files#diff-686e172db95bb90984aec1bc804d5e5e) for an example.)
- [#15551](https://github.com/OpenRA/OpenRA/pull/15551): Review this [diff](https://github.com/OpenRA/OpenRA/pull/15551/files#diff-a4fde449b27c58d9f67f3b24e82faadc). `editor.yaml` needs those additions to be able to make use of the new `ActorEditLogic`.
- [#15942](https://github.com/OpenRA/OpenRA/pull/15942): The buttons inside `settings.yaml` were reordered, so that debug settings are hidden behind an extra setting. See the [diff](https://github.com/OpenRA/OpenRA/pull/15942/files#diff-5a3a164558cba9f2343857de52682c86).
- [#14875](https://github.com/OpenRA/OpenRA/pull/14875): Normal music sliders are replaced by an `ExponentialSlider`.
- [#15357](https://github.com/OpenRA/OpenRA/pull/15357): *TODO*
- Editor actor panel: [#15551](https://github.com/OpenRA/OpenRA/pull/15551), [#15881](https://github.com/OpenRA/OpenRA/pull/15881)
- [#15390](https://github.com/OpenRA/OpenRA/pull/15390): `ChatLineSound` / `ClickSound` / `ClickDisabledSound` to metrics.yaml
- [#15652](https://github.com/OpenRA/OpenRA/pull/15652): `Palettes` section removed from cursors.yaml, now references palettes defined on the world.

## Playtest 20190106 to Playtest 20190209 / Release <next>

### Mission browser group definitions

The named categories in the singleplayer mission browsers now only list maps that are shipped directly with the mod (custom missions will be listed in the "Missions" category), and are now listed using the oramap/directory name instead of a file path (e.g. `nod01` instead of `./mods/cnc/maps/nod01`).

If your mod defines missions, you will need to manually update the mission paths to restore the groupings.

See [#16041](https://github.com/OpenRA/OpenRA/pull/16041) for more details.