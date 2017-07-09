___This page is an incomplete stub.  Please help us expand it with more content!___

It is no longer necessary to update your mod for every new OpenRA release, but if you want to take advantage of new engine features then the following outline explains how to update your mod:
* Make sure you have a backup of your mod directory.  The upgrade probably won't work the first time.  We *strongly* recommend that you use git to manage your mod development.
* Read the [changelog](https://github.com/OpenRA/OpenRA/wiki/Changelog) for the new release, paying close attention to any warnings or instructions in the "Engine / Modding" section.
* Check for new versions of this mod template, and copy any new or updated files into your mod.
* Update the `ENGINE_VERSION` setting in `mod.config` to the new engine version, and then run `make` / `make.cmd` to fetch and compile the new engine version.
* Use `OpenRA.Utility.exe`'s `--upgrade-mod` command to automatically update your mod rules for most of the changes in the new engine.  Pay close attention to any error messages, you may need to manually change some of your rules before or after the utility successfully completes.
* `OpenRA.Utility.exe` may make unwanted changes (e.g. changing formatting or discarding comments), so we recommend using a git client to preview the automated changes, and discard or manually fix any unwanted changes.