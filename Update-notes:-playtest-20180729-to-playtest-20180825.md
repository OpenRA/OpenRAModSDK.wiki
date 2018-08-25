The following compatibility changes have been made between release-20180729 and playtest-20180825.
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

## Chrome changes for player authentication
Some further changes were made to the player profile UI:

- [*chrome.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-d8af401a3450c6f1a44d50ecdb96f930) needs two new entries, `authentication` and  `authentication-disabled` with respective glyphs added to the uibits (chrome.png).

- In [*lobby-servers.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-e747fcd759db691efb018d4ccc042a11) and [*multiplayer-browser.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-af4886fe0227d2da28d76ab4a9082544) `Image@REQUIRES_AUTHENTICATION` should be added next to `Image@PASSWORD_PROTECTED`.