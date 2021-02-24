
| :warning: Warning :warning: |
| :---------------------: |
|  Travis CI is no longer supported in the 20210131 and newer Mod SDK releases.<br>The Mod SDK now integrates with GitHub Actions, which do not require this manual configuration. |


Travis CI is a free continuous integration service that integrates well with GitHub.
The OpenRA Mod SDK includes a default Travis configuration file that:
* Tests your mod for known common errors when you push a new commit
* Automatically generates installers for Windows and macOS when a Git tag is pushed to the repository

The guide below explains how to enable Travis CI on your mod repository:

## Generate a Deployment API Key

* Go to https://github.com and log in with your GitHub account
* Open your profile settings by hovering over your name/picture in the top-right corner and selecting Settings
* Select Personal access tokens from the sidebar:

<img width="248" src="http://i.imgur.com/x25ot7e.png">

* Generate a new token, enabling the `public_repo` scope:
<img width="573" src="http://i.imgur.com/qgK2lPW.png">

* Copy the generated code.

:warning: This code grants read-write access to your repository.  Keep it safe! :warning:

## Configure Travis-CI
* Go to https://travis-ci.org/ and log in with your GitHub account.
* Open your profile settings by hovering over your name/picture in the top-right corner and selecting Accounts
* Toggle the slider to enable travis-ci on your mod repository (select your mod Organization from the left sidebar if necessary):
<img width="325" src="http://i.imgur.com/J89DyEq.png">

* Press the gear icon next to the slider to enter the mod repository settings page
* Configure the build settings as follows:
<img width="654" src="http://i.imgur.com/5Pda0Gn.png">

* Add an environment variable with the name GH_DEPLOY_API_KEY and for its value paste the GitHub API token that you created above.  Make sure that "Display value in build log" is disabled.  Don't forget to press the Add button!
<img width="780" src="http://i.imgur.com/6nDLVY1.png">

You're now ready to go!  View the status of your latest commits from the Travis-CI dashboard, or push a git tag to automatically generate mod installers!

For more information refer to the following links:
* [GitHub about scopes for oauth apps](https://developer.github.com/apps/building-integrations/setting-up-and-registering-oauth-apps/about-scopes-for-oauth-apps/)
* [Travis-CI Getting started](https://docs.travis-ci.com/user/getting-started/)
* [Travis-CI Releases](https://docs.travis-ci.com/user/deployment/releases/)