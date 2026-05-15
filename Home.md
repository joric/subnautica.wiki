Welcome to the subnautica wiki! Also see my [Stalker 2](https://github.com/joric/stalker/wiki/) and [Supraworld](https://github.com/joric/supraworld/wiki/) wikis.

Game updated to 113109 (2026-05-14). Markers for 112084 and 113109 ought to be identical (map data is the same).

* Live demo: https://joric.github.io/subnautica/
* Source code: https://github.com/joric/subnautica/

## Useful Items

* Search for EssentialZip3 to find the tadpole base key.
* Search for generators (e.g. LowerGeneratorControl) and teleport to them if needed (see cheats)
* Search for ResonatorV2 (Feedback Resonator) blueprints, you need it to cure plants. 

## Cheats

* Use crosshair icon in the marker popup to copy coordinates, use UE4SS to enable `XTeleportTo` command. 
* You can't fully fix broken Fabricator in lifepod, build a new one in a new base.
* No way to summon items for now, `spawn <type>` doesn't work in UE4SS.

## Development

All scripts are included, see scripts directory and js directory.

* Uses FModelReader.js to write markers and cue4parse to export data https://github.com/joric/CUE4Parse.CLI/wiki
* Install ue4ss to peek object ID and to dump usmap. See https://github.com/joric/SupraTools/wiki how to use ue4ss.


### UE4SS

You can try ue4ss LineTraceMod (F3 to get object name). Sadly, no debug console and debug camera is locked. For some reason, in newer games (Subnautica 2 is UE 5.6), ConsoleEnablerMod doesn't work. It appears that when `Engine.ConsoleClass` isn't the default. Using the default console `StaticFindObject("/Script/Engine.Console")` makes it work again. 

```diff
--- ue4ss/Mods/ConsoleEnablerMod/Scripts/main.lua	Fri May 15 03:02:33 2026
+++ ue4ss/Mods/ConsoleEnablerMod/Scripts/main.lua	Fri May 15 03:02:47 2026
@@ -47,7 +47,7 @@
     local Engine = UEHelpers.GetEngine()
     if not Engine:IsValid() then print("[ConsoleEnabler] Was unable to find an instance of UEngine\n") return end
 
-    local ConsoleClass = Engine.ConsoleClass ---@type UClass
+    local ConsoleClass = StaticFindObject("/Script/Engine.Console") ---@type UClass
     local GameViewport = Engine.GameViewport
     if (GameViewport:IsValid() and GameViewport.ViewportConsole:IsValid()) then
         -- Console already exists, let's just remap the keys
```

Still, `toggledebugcamera` prints "this command is disabled in the build". It works in code but camera appears locked. My SupraTools debug camera mod still can teleport you to cursor but you can't fly or steer in debug mode. Noclip mods don't work for some reason too, `PlayerController.Pawn:SetActorEnableCollision(false)` doesn't seem to affect player collisions.

### SubMods

Working UE4SS console commands (with the patch above):

* `slomo N` - speeds the game up Nx, `slomo 1` sets speed back to normal. I usually move with `slomo 8`.
* `teleport` - teleports to cursor.

Added some scripts (you don't really need them since console commands work):

* `SpeedMod.lua` - Press X to toggle speed (1x <-> 8x)
* `TeleportMod.lua` - Click Alt+LMB to teleport to cursor

The latter also add `XTeleportTo` console command, e.g. open console with `~`, type `XTeleportTo 0 0 1000`, Enter.

## References

* https://www.nexusmods.com/subnautica2/mods/26 Subnautica 2 FreeCamera Mod (needs SML mod to work)
