The following compatibility changes have been made between release-20181215 and playtest-20190106.
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

### Manual chrome yaml adjustments

- [#15595](https://github.com/OpenRA/OpenRA/pull/15595): Review this [diff](https://github.com/OpenRA/OpenRA/pull/15595/files#diff-1756099646b548b8f0ff81da2128e71a). The child `Label@LABEL_CHATTYPE` of `TextField@CHAT_TEXTFIELD` in `lobby.yaml` was replaced by an own `Button@CHAT_MODE`.

| :warning: Warning :warning: |
| :---------------------: |
|  The content of this page is incomplete. The following PRs contain changes that should be mentioned on this page - please review these and update your mod as required. |

* [#15652](https://github.com/OpenRA/OpenRA/pull/15652)
* [#15669](https://github.com/OpenRA/OpenRA/pull/15669)
* [#15676](https://github.com/OpenRA/OpenRA/pull/15676)
* [#15551](https://github.com/OpenRA/OpenRA/pull/15551)
* [#15942](https://github.com/OpenRA/OpenRA/pull/15942)
* [#14875](https://github.com/OpenRA/OpenRA/pull/14875)
* [#15357](https://github.com/OpenRA/OpenRA/pull/15357)
* Editor actor panel: [#15551](https://github.com/OpenRA/OpenRA/pull/15551), [#15881](https://github.com/OpenRA/OpenRA/pull/15881)
* [#15390](https://github.com/OpenRA/OpenRA/pull/15390): `ChatLineSound` / `ClickSound` / `ClickDisabledSound` to metrics.yaml
* [#15652](https://github.com/OpenRA/OpenRA/pull/15652): `Palettes` section removed from cursors.yaml, now references palettes defined on the world.