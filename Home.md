Welcome to the subnautica wiki! Also see my [Stalker 2](https://github.com/joric/stalker/wiki/) and [Supraworld](https://github.com/joric/supraworld/wiki/) wikis.

Game updated to 113109 (2026-05-14). Markers for 112084 and 113109 ought to be identical (map data is the same).

* Live demo: https://joric.github.io/subnautica/
* Source code: https://github.com/joric/subnautica/

## Development

All scripts are included, see scripts directory and js directory.

* Uses FModelReader.js to write markers and cue4parse to export data https://github.com/joric/CUE4Parse.CLI/wiki
* Install ue4ss to peek object ID and to dump usmap. See https://github.com/joric/SupraTools/wiki how to use ue4ss.
* You can also try ue4ss LineTraceMod (F3 to get object name). Sadly, no debug console and debug camera is locked.

### UE4SS

For some reason, in newer games (Subnautica 2 is UE 5.6), ConsoleEnablerMod doesn't work. Looks like the devs have disabled the console by overriding it with their own console class. Using the default console, via `StaticFindObject("/Script/Engine.Console")`, makes it work again. 

## Notable Items

* Search for EssentialZip3 to find the tadpole base key.

