The following compatibility changes have been made between release-20180307 and releases 20180923 / 20181215.
Some of these changes will require manual actions on your part before you can run the [semi-automated mod updater](https://github.com/OpenRA/OpenRAModSDK/wiki/Updating-to-a-new-SDK-or-Engine-version).

# Release 20180307 to Playtest 20180729

## ColorValidator pre-set color choices

The `ColorValidator` definition in mod.yaml now accepts a `TeamColorPresets` definition.  The color picker preset list will be empty if this is not defined [see [#14853](https://github.com/OpenRA/OpenRA/pull/14853)].

## Additional mod metadata options

Mods should define additional fields in their mod.yaml `Metadata` section [see [#15185](https://github.com/OpenRA/OpenRA/pull/15185)]:
* `Website` defines a URL to their mod's website.
* `WebIcon32` defines a URL to a 32x32px mod icon (this should match `icon.png` in your mod directory).

These fields will be used in the online game listings to provide more visibility for your mod.

Mods can now optionally define their own credits file that will be displayed in a tab in the in-game Credits menu [see [#15204](https://github.com/OpenRA/OpenRA/pull/15204)].

Add a `ModCredits` block your mod.yaml like so:
```
ModCredits:
	ModTabTitle: My Short Title
	ModCreditsFile: mymod|AUTHORS
```

## MiniYaml comment changes

The MiniYaml parser now parses comments instead of discarding them.  This means that they must now obey the standard rules for indentation.  You must manually search for comments and make sure that the comment character is indented at the appropriate level.  For example:
**INCORRECT**:
```
Packages:
# Load packages from the support directory
	~^Content/mymod
```

**CORRECT**:
```
Packages:
	# Load packages from the support directory
	~^Content/mymod
```

**INCORRECT**:
```
 pips:
 	groups:
 		Start: 8
 		Length: 10
 		Offset: 9, 5
 	medic:
 		Start: 20
#	ready:
#		Start: 3
#	hold:
#		Start: 4
 	tag-fake:
 		Start: 18
 		Offset: 0, 2
```

**CORRECT**:
```
 pips:
 	groups:
 		Start: 8
 		Length: 10
 		Offset: 9, 5
 	medic:
 		Start: 20
	#ready:
	#	Start: 3
	#hold:
	#	Start: 4
 	tag-fake:
 		Start: 18
 		Offset: 0, 2
```

These changes *must* be made before attempting to run the semi-automated rule updater.

## Shp(TD) automatic MouseBounds changes.

The Shp(TD) format loader now trims empty space from frames.  This changes the automatic bounds that are calculated by the `Interactable` or `Selectable` traits for your units mouse area and selection rectangle.
If your mod uses Shp(TD) for actor artwork then you may wish to define custom `Bounds` on the `Selectable` or `Interactable` traits to restore the previous selection rectangles [see [#15198](https://github.com/OpenRA/OpenRA/pull/15198) for examples].

## EditorPlayer actor.

The map editor now requires an `EditorPlayer` actor that has the traits `AlwaysVisible` and `Shroud`.
You must add manually define this actor in your `player.yaml` (or a different rule file of your choice).

## Chrome changes for player authentication

[Forum](https://forum.openra.net/) accounts are now integrated as player accounts ([#15333](https://github.com/OpenRA/OpenRA/pull/15333)). This comes with a set of changes to the UI (chrome yamls). It is best you view what changes were made to the default mods directly (the file names are links to the changes to the `cnc` mod) to understand what you have to add, remove or replace.


- [*chrome.yaml*](https://github.com/OpenRA/OpenRA/pull/15333/files#diff-d8af401a3450c6f1a44d50ecdb96f930) needs four new entries, `admin-registered`, `admin-anonymous`, `player-registered` and `player-anonymous` with respective glyphs added to the uibits (chrome.png).


- [*ingame-infostats.yaml*](https://github.com/OpenRA/OpenRA/pull/15333/files#diff-7167ea36dfded604099a8b6cff0bd3d3):
	* `Image@PROFILE` and `ClientTooltipRegion@PROFILE_TOOLTIP` are required as children of the existing `Container@PLAYER_TEMPLATE`.
	* `ClientTooltipRegion@CLIENT_REGION` was removed.


- In [*lobby-players.yaml*](https://github.com/OpenRA/OpenRA/pull/15333/files#diff-e51a9da1e282a40871b29c02b08e21ff) `Container@TEMPLATE_EDITABLE_PLAYER`, `Container@TEMPLATE_NONEDITABLE_PLAYER`, `Container@TEMPLATE_EDITABLE_SPECTATOR` and `Container@TEMPLATE_NONEDITABLE_SPECTATOR` received the same set of changes:
	* `Image@ADMIN_INDICATOR` was removed.
	* `CLIENT_REGION` was replaced by `LATENCY_REGION`, with `CLIENT_TOOLTIP` being replaced by `LATENCY_TOOLTIP`.
	* `Image@PROFILE` and `ClientTooltipRegion@PROFILE_TOOLTIP` were added to _both_ the children of the container and to the children of each `DropDownButton@PLAYER_ACTION`.


- [*mainmenu.yaml*](https://github.com/OpenRA/OpenRA/pull/15333/files#diff-d50cd1f68577e12d8a6da5946e5c7869) received a new `Container@PLAYER_PROFILE_CONTAINER` entry.


- [*tooltips.yaml*](https://github.com/OpenRA/OpenRA/pull/15333/files#diff-153f1fec6eb72e008ed6a5ce7d150f34):
	* `CLIENT_TOOLTIP` was renamed to `LATENCY_TOOLTIP` and uses the `LatencyTooltipLogic` now.
	* `INGAME_CLIENT_TOOLTIP` changed to `ANONYMOUS_PLAYER_TOOLTIP` and uses the `AnonymousProfileTooltipLogic`.
	* A new `Container@REGISTERED_PLAYER_TOOLTIP` was added.


- A new [*playerprofile.yaml*](https://github.com/OpenRA/OpenRA/pull/15333/files#diff-8f1898ab9ad58a5918935a8e750f39b4) was added.


## Chrome changes for player authentication
Some further changes were made to the player profile UI:

- [*chrome.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-d8af401a3450c6f1a44d50ecdb96f930) needs two new entries, `authentication` and  `authentication-disabled` with respective glyphs added to the uibits (chrome.png).

- In [*lobby-servers.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-e747fcd759db691efb018d4ccc042a11) and [*multiplayer-browser.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-af4886fe0227d2da28d76ab4a9082544) `Image@REQUIRES_AUTHENTICATION` should be added next to `Image@PASSWORD_PROTECTED`.

# Playtest 20180729 to Playtest 20180825 / Release 20180923 / Release 20181215

## Chrome changes for player authentication
Some further changes were made to the player profile UI:

- [*chrome.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-d8af401a3450c6f1a44d50ecdb96f930) needs two new entries, `authentication` and  `authentication-disabled` with respective glyphs added to the uibits (chrome.png).

- In [*lobby-servers.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-e747fcd759db691efb018d4ccc042a11) and [*multiplayer-browser.yaml*](https://github.com/OpenRA/OpenRA/pull/15504/files#diff-af4886fe0227d2da28d76ab4a9082544) `Image@REQUIRES_AUTHENTICATION` should be added next to `Image@PASSWORD_PROTECTED`.