Steam ROM Manager supports the following options/commands in its command line interface:

* `--help`. Displays the command list and their usage information.
* `--version`. Displays the current SRM version.
* `list`. Displays the names, ids, and enabled statuses of all parsers currently managed by SRM. For example it might output:


![srmexample](https://user-images.githubusercontent.com/4482454/231292679-28b12fcf-4c16-43f3-bc96-b63ac505c358.png)


* `enable`. Command to enable parsers, either by ids or by names:


  * `enable 16789897872682375 159322320831491591`
  * `enable --names "Brawl Mods" "Slippi (GC, Wii)"`

* `disable`. Command to disable parsers, either by ids or by names:

  * `disable 16789897872682375 159322320831491591`
  * `disable --names "Brawl Mods" "Slippi (GC, Wii)"`

* `add`. Runs all enabled parsers and saves apps to steam.
* `remove`. Runs all enabled parsers and removes apps from steam.
* `nuke`. Removes all of SRM changes to your steam library.

Make sure Steam is fully exited before using `add`/`remove`/`nuke`. If Steam is running apps will be added/removed, but categories won't.