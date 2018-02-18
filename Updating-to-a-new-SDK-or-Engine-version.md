Building your mod against the Mod SDK ensures that new OpenRA releases will not impact your mod – your project maintains its own version of the OpenRA engine, and you are free to update it (or not) on your own schedule.

The Mod SDK template will be updated periodically to target newer OpenRA engine versions.  The steps below outline the procedure for updating your own files:

* Make sure you have a backup of your project.  If something goes wrong you may end up with a corrupted mod.  We *strongly* recommend that you use git to manage your mod development.
* Read the [changelog](https://github.com/OpenRA/OpenRA/wiki/Changelog) for the new release, paying close attention to any warnings or instructions in the "Engine / Modding" section.
* Check for new versions of this mod template, and copy any new or updated files into your project.
* Update the `ENGINE_VERSION` setting in `mod.config` to the new engine version, and then run `make` / `make.cmd` to fetch and compile the new engine version.
* Use `OpenRA.Utility.exe`'s `--upgrade-mod` command to automatically update your mod rules for most of the changes in the new engine.  Pay close attention to any error messages, you may need to manually change some of your rules before or after the utility successfully completes.

:warning: :warning: :warning:The current version of the `--upgrade-mod` command is designed for internal use, and is not user friendly.  There is a plan to replace this with a new system that is easier to use and support (see [OpenRA/OpenRA#14600](https://github.com/OpenRA/OpenRA/issues/14600)), but the OpenRA project lacks development manpower and needs help to finish this work.  The OpenRA developers are not able to provide support for the current version of the mod upgrade, so we recommend asking other modders for help. :warning: :warning: :warning:


