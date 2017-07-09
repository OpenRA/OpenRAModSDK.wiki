___This page is an incomplete stub.  Please help us expand it with more content!___

When you are ready to release your project, you can generate installers for your players.
The mod SDK currently supports generating installers for Windows and macOS only.  If you would like to support additional platforms then please consider filing a pull request!

##### Automatic builds
You can configure GitHub and Travis-CI to automatically build installers when you push a git tag:

* Review the packaging configuration in `mod.config` and update as necessary.
* TODO: Provide instructions for configuring Travis for automatic compilation
* TODO: Provide instructions for `git tag`.

##### Manual builds
* Review the packaging configuration in `mod.config` and update as necessary.
* Open a terminal in the SDK root directory.
* Run `./packaging/package-all.sh <version tag> <path to output directory>`. The version tag will be automatically written into your mod.yaml and installer filenames.  For example, to compile an "alpha-1.0" release and save the output files to your home directory, you would run `./packaging/package-all.sh alpha-1.0 ~`.