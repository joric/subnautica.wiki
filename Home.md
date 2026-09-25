Welcome to the subnautica wiki! Also see [Stalker 2](https://github.com/joric/stalker/wiki/), [Supraworld](https://github.com/joric/supraworld/wiki/), [SupraTools](https://github.com/joric/SupraTools/wiki) and [CUE4Parse-Python](https://github.com/joric/CUE4Parse-Python/wiki) wikis.

Game updated to 113109 (2026-05-14). Markers from 112084 (2026-05-02) ought to be identical (map data is the same).

* Live demo: https://joric.github.io/subnautica/
* Source code: https://github.com/joric/subnautica/
* Tileset: https://github.com/joric/subnautica2_tileset/
* Reddit: https://www.reddit.com/r/subnautica/comments/1tqt0uz/subnautica_2_map_in_full_128k_resolution/

## Usage

* You can rotate the map with RMB. Press R (or click on the compass) twice to reset bearing and switch between 2D and 3D.
* You can drag player position marker to your desired position and get directions from it in marker popups.
* Use crosshair icon in the marker popup to copy coordinates, use UE4SS to enable `XTeleportTo` command.
* Click on the bottom separator in the marker popup to show/hide marker data in JSON.

## Playthrough

* Search for EssentialZip3 to find the tadpole base key (deepest blackbox in hot caves).
* You can't fix broken Fabricator in lifepod, you need a new one, and weapon upgrade station too.
* Search for ResonatorV2 (Feedback Resonator) blueprints, cure the bloom nodes (only shoot shiny ones). 
* Craft an organic scanner with upgrade tool, repair the turbine, enable alien consoles (middle buttons too).
* Scan Rosetta Stone with a bioscanner to be able to translate alien messages.
* Go to observatory near alien ruins, open the door, press things, see final screen.

## Cheats

There is a couple of UE4SS scripts in the scripts directory, install UE4SS, put scripts there.

* `SpeedMod.lua` - uses `slomo x` console command. Press X to toggle games speed (1x <-> 8x).
* `TeleportMod.lua` - teleports where you aim (same as `teleport` but ignores path finding). Press Alt+LMB to teleport.
* Also adds `XTeleportTo` console command, you cand copy the coordinates from the crosshair icon (`warp` doesn't work).
* Use Console Commands mod to spawn items: https://www.nexusmods.com/subnautica2/mods/41 (`summon` doesn't work).
* Use FreeCamera noclip mod: https://www.nexusmods.com/subnautica2/mods/26 (Backspace to fly, Ctrl+F1 to teleport).

Besides the blocked debug console issue, `toggledebugcamera` prints "this command is disabled in the build". After toggling in code the camera appears locked. My debug camera mod can teleport to cursor but you can't fly or steer. Old noclip mods don't work for some reason too, `PlayerController.Pawn:SetActorEnableCollision(false)` doesn't seem to affect collisions. 

### UE4SS

Install ue4ss to peek object ID and to dump usmap. See https://github.com/joric/SupraTools/wiki how to install ue4ss.

At the moment, most old issues were fixed and merged. Latest UE4SS doesn't need engine version or FText constructor now.

* FText support is now in the core: https://github.com/UE4SS-RE/RE-UE4SS/pull/1139
* Version detection for 5.6 was merged: https://github.com/UE4SS-RE/RE-UE4SS/pull/1253
* Debug console enabler for Subnautica 2 was also merged: https://github.com/UE4SS-RE/RE-UE4SS/pull/1252

## Development

See scripts directory for the toolset: https://github.com/joric/subnautica/tree/main/scripts

### Markers

* Use [FModelReader.js](https://github.com/joric/subnautica/blob/main/js/FModelReader.js) to write markers and cue4parse to export data https://github.com/joric/CUE4Parse.CLI/wiki

Note that some tilesets need EPSG3857 to load, and LatLng is non-uniform, see [pointFitting.js](https://gist.github.com/joric/58948b4d8ed6ced8cd0c698d4cb77adb).

### Tileset

I wrote tile capture for Unity games (see https://github.com/joric/windlands/wiki/) but not for UE, so this is new.

There are two ways to capture tileset images in UE5, `HighResShot` from console, and `ExportRenderTarget` API (better).

* Script in question: [TileCaptureRT.lua](https://github.com/joric/subnautica/tree/main/scripts/ue4ss/Mods/SubTools/Scripts/TileCaptureRT.lua) (Ctrl+F to capture, Ctrl+R to reload after editng). There's also [TileCaptureRT_dev.lua](https://github.com/joric/subnautica/tree/main/scripts/ue4ss/Mods/SubTools/Scripts/TileCaptureRT_dev.lua).
* Also see [ToggleEffects.lua](https://github.com/joric/subnautica/blob/main/scripts/ue4ss/Mods/SubTools/Scripts/ToggleEffects.lua) (Press Alt+E to toggle). This is where I tried to fix the lighting (unused now).

TL;DR: you use `r.Fog 0` to disable fog, `r.Water.WaterMesh.Enabled 0` in console to disable water.
Then you create a `SceneCapture2D` capture class and RT with `CreateRenderTarget2D`. 
Then move the actor and call `ExportRenderTarget` to save the tile.
The problem is that streaming is slow and you have to move the streaming agent and wait to load the chunks.

Some areas lack details at first but you can snap them with different camera height without affecting the rest of the set.
Here are some individual chunks I tried to capture first, note the wrong camera angle.

lifepod | planetary | turbine
---|---|---
![lifepod](https://github.com/user-attachments/assets/50caf09e-7441-4cc3-90c9-8221d498f3a7)|![planetary](https://github.com/user-attachments/assets/82d910ee-b20e-4978-953b-7c34c69b16f8)|![turbine](https://github.com/user-attachments/assets/d71a1430-92b1-407f-b93c-b002335d41fe)

it's hard to tell which commands can work from UE4SS script and which you have to enter manually from the console, and which don't work at all, so check if commands really do something.

* Used `r.TonemapperGamma 10` to boost the brightness (may need `r.EyeAdaptationQuality 0`).
* `wp.Runtime.OverrideRuntimeSpatialHashLoadingRange -grid=0 -range=500000` supposedly forces chunk loading.
* Try capturing at Epic graphics settings. The picture changes a LOT (remove vignetting with `CaptureSource = 3`).
* To disable shadows, use `r.Shadow.Virtual.Enable 0`, `r.Shadow.DistanceScale 0.001` in low settings (maybe there's more).
* To disable ocean in lua: `FindFirstOf("WaterBodyOceanComponent"):SetHiddenInGame(bHide, true)`.
* To disable fog in lua: `FindFirstOf("ExponentialHeightFogComponent"):SetHiddenInGame(bHide, true)`.

Used `wp.Runtime.ToggleDrawRuntimeHash2D` to show capture sources (first one is player, 2-nd one is capture agent):

![](https://github.com/user-attachments/assets/96a5ce28-1e16-449b-85d1-f6dc83f7a5eb)

Speaking of chunks and grids, the base landscape grid size is 12800 units, however, the geometry cells are hierarchical and can be any size, so the grid is mostly irrelevant. You can choose the chunk size arbitrarily, I chose 9375 units because 9,375 x 32 = 300,000 units, which covers the map nicely (I wanted to maximize effective resolution), and with 4k tiles you get a 128k map.

![](https://raw.githubusercontent.com/joric/subnautica/refs/heads/main/scripts/color.jpg)
<br>_color.jpg, 4096x1920. All chunks combined in a single picture I used to draw regions. There's also [mask.png](https://raw.githubusercontent.com/joric/subnautica/refs/heads/main/scripts/mask.png) used to clip the map._

After you got all the chunks in png, merge them with `vips arrayjoin`, apply the mask and export tiles with `vips dzsave`:

```cmd
vips extract_band mask.png a.v 3 --vips-progress
vips resize a.v alpha.v 32 --vips-progress
vips bandjoin "merged.v alpha.v" masked.v --vips-progress
vips dzsave masked.v %dstdir% --layout google --tile-size 512 --suffix .webp[Q=75] --centre --vips-progress
```

* More on stacking and tiling large images here: https://github.com/joric/subnautica2_tileset/wiki
* If you know how to load geometry reliably, or how to capture depth, or have questions - write me at the [issues](https://github.com/joric/subnautica/issues) section.

### Regions

They are defined poorly. The best looking result would be (I guess) to render heatmaps of biome tags and zone markers, then overpaint a 8-32k region map in Photoshop, then autotrace it for TopoJSON, see https://github.com/joric/stalker/wiki#regions

#### Biomes

Besides the Biome_Color virtual texture, we can extract per-mesh biome classification and use that data for biome bounds. For each `StaticMeshActor` in every `L_Main` cell, follow `RootComponent` - `StaticMesh` reference to determine which biome subdirectory the mesh lives in `/Game/Art/Environment/Biome/<BiomeName>`. It's really not too precise though, as there's no clear boundaries. This one map does just that: https://wikily.gg/subnautica-2/maps/

#### Edge Volumes

Those are `BP_EdgeOfWorldVolume_C` that have associated collider volumes (can be scaled and rotated). They are used in the game as Early Accesss bounds. They are rotated thin strips, just about 100 units (1 meter) thin and 1000 meters tall.

#### Zone Volumes

The zones can be built from `UWEBoxWorldZone` box components. Each one references a `UWEWorldRegionDataAsset` whose `RegionTag` looks like `WorldPopulation.Region.CoralGardens.Plateaus`. It's not too precise as well, just a bunch of rectangles. There are 224 Axis-aligned bounding boxes (AABB) that seem to be the exact way of how the game detects the map region.

If you make a mod it's very simple to walk through all the `UWEBoxWorldZone` types and hit-test the player against them (or, better, hook on overlap or something). Each zone is referenced by multiple boxes that roughly approximate the region.

![](https://github.com/user-attachments/assets/f9ca0da8-232e-4383-8a96-8a0210417346)
<br>_Edge Volumes (BP_EdgeOfWorldVolume_C) and Zone Boxes (UWEBoxWorldZone) used in the game for region detection._

#### Fake Regions

I used a map from reddit to draw /regions onto a 4096p image and vectorize it (boundaries are drawn after the Reddit post).
The exact boundaries are kind of fake, but the placement and names are based on UWEBoxWorldZone volumes, which are real.

![](https://raw.githubusercontent.com/joric/subnautica/refs/heads/main/scripts/regions.png)
<br>_regions.png, 4096x1920. Based on [region map by /u/in-need-of-funds](https://www.reddit.com/r/subnautica/comments/1tdocnh/unofficial_sn2_map_based_on_map_genie/). This file is not in the game resources, it's hand-drawn._

After running `make_regions.py`, load raw `regions.json` into [mapshaper.org](https://mapshaper.org/), and simplify it to about 10%. Then open its internal console and clean it up with `-clean` and `-explode`. Use `-buffer -2` to contract the polygons inward for thicker boundaries (optional, you could draw inset lines and use TopoJSON, but Maptalks does not support that at the moment). Use the selection tool to select each polygon one by one, press "Keep", and export to GeoJSON.

This pipeline is currently fully scripted, use `npm install -g mapshaper` to install CLI tool. Scripts in question:

* https://github.com/joric/subnautica/blob/main/scripts/make_regions.cmd
* https://github.com/joric/subnautica/blob/main/scripts/make_regions.py

The result is something like that: https://raw.githubusercontent.com/joric/subnautica/refs/heads/main/data/regions.json

### Region names

I use original English names from zone boxes. There may be localization issues, 
because some of them are autotranslated (they are not in the game) but the English ids are original, see:

* https://github.com/joric/subnautica/blob/main/scripts/make_regions.py
* https://github.com/joric/subnautica/blob/main/data/strings.json

Write me to the issues section if you want to change translation.

### Region maps

* https://wikily.gg/subnautica-2/maps/ - datamined regions, made from weighted region boxes (kind of low res still).
* https://game8.co/games/Subnautica-2/archives/599258 - schematic map, [3558x3558 jpg image](https://assets.game8.jp/uploads/TAy7jfeXHBT5GjhYEc2nVaUkrK2ufT.jpg).
* https://steamcommunity.com/sharedfiles/filedetails/?id=3731278931 - another hand-drawn region map.

### Virtual Textures

There are three large streaming textures, similar to stalker 2 UDIM texture, all 1.2gb in DXT5, 16k textures: 

* `SVT_Landscape_Biomes_Color.uasset` (looks like biome mask)
* `SVT_Landscape_Main_Color.uasset` (just gaussian noise)
* `SVT_Landscape_SparsePlains.uasset` (just noise with a hole in the middle)

FModel can't open them because of `multiple pixelformats/colortypes in a single virtual image is not supported`.
Preliminary patch: [rvt.patch](https://gist.github.com/joric/2a4d4ada2317cdd1d60eff8320aa28fa). Or you can simply replace `throw` with `contunue` to skip normals/speculars.

Biomes_Color | Main_Color | Sparse_Plains
---|---|---
![Biomes_Color_r](https://github.com/user-attachments/assets/a96e5808-6369-4f5b-a5db-3ea82965fd50) | ![Main_Color_r](https://github.com/user-attachments/assets/e9338b0e-68fd-4b46-9cd0-1851b84c8fa4) | ![Sparse_Plains_r](https://github.com/user-attachments/assets/4112c5ea-1f0f-4fe9-803b-908c9590fdf9)

The textures don't look like much (they are mostly gaussian noise, if I saved them right), and they all are only 16k (16384x16384 pixels), and the region is tiny so they look really pixelated on a map scale, borderline unusable.

The Biomes Color map could hint at the map size (about 20x20 km with only about 3x1.5 km actually used), but it's too grainy for the vector map. These textures are an exemplary waste of space, they take about 4Gb of the 17Gb release build.

### Heightmaps

Regarding height maps, capture object doesn't seem to capture depth information no matter the mode (cap.CaptureSource = 7 supposed to be SceneDepth), it always captures color. Using a custom shader would probably require a BP mod.

Figures *.umap objects actually contain heightmap textures inside! There are `LandscapeComponent` objects in `_Generated_` umaps, and small 64-128p `HeightmapTexture` bitmaps, FModel can export texture in the context menu, [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI/wiki) 0.1.7, also supports them now (use `-f png` flag for umap resources).

Also, there are proxy textures, namely `5HUK19OPVGUW36MF6O7SXPENX.umap` contains `MaterialInstanceConstant` with 1024p `L_Main_MainGrid_L1_X-22_Y34_Z-2T_LandscapeStreamingProxy_40BMEGHX6CNFLQZE2TM1YMD4N_254_1_7_0_BaseColor` texture. There are BaseColor, MRS (Metal-Roughness-Specular), and Normal texture types. You can try stitching them with PIL if you figure out the ordering, but it looks like there are some misses (I got only about 38 different chunks there, 115 images total).

**Upd**. There's an exporter issue in 0.1.8, same umap may reuse texture name, e.g. `Heightmap_0.png` at diferent index. See https://github.com/joric/CUE4Parse-Python, it doesn't have this issue.

### Tree

The "Tree" is super-fake, it does nothing, doesn't even have collisions and it's about as large as the rest of the map. It's called "Titan Rockbore". It's not in the middle of the world, Coordinates are (approx.) -134887, 219984. It's a compound object, see `Content/Art/Environment/Biome/WorldTree`. From description (`DA_TitanRockbore_DatabankEntry.uasset`): _This enormous colony organism (Lithodont titanicae) resembles a spinal cord protected by a thick crablike shell. It extends beyond scanner range in both directions, growing through fractures in the seabed rock._

## References

### Other Maps

In order of stumbling upon/budget/quality/whatever. Maps started popping up at May 14 2026 after the official release date. Looks like some of them (IGN?) were prepped before the release (112084 build from 2026-05-02 has the same data).

1. https://mapgenie.io/subnautica-2/maps/world - uses Mapbox, 64k (8..16), distorted tileset, EPSG3857 CRS. ([reddit](https://redd.it/1te1vx8))
2. https://wikily.gg/subnautica-2/maps/ - lots of game data and possible opensource later https://github.com/wikily-gg
3. https://subnautica2.gg/map - MapLibre. Mapgenie tileset (custom now). Shows directions. Has items database. ([reddit](https://redd.it/1tfp5nu))
4. https://wand.com/maps/subnautica-2/proteus - uses Mapbox, 32k (0..6) custom tileset. Can rotate. Multilingual. ([reddit](https://redd.it/1te1vx8))
5. https://metaforge.app/subnautica-2/map/main - original Mapgenie-looking tileset, somehow taken from another angle.
6. https://game8.co/games/Subnautica-2/archives/599258 - simplified vector-art map image with hand-drawn regions.
7. https://techraptor.net/maps/subnautica-2/ - looks like an original 16k snapshot but with a LOT of dead space.
8. https://gmtreks.com/subnautica-2 - looks like colorgraded wand.com tileset. Has guide and creatures db. ([reddit](https://redd.it/1tgtxj7))
9. https://interactivemap.app/subnautica-2/maps/proteus - Mapgenie tileset. ([reddit](https://redd.it/1tfztsg))

And there are much, much more. Probably a few dozen now.

Mapgenie belongs to IGN / ZiffDaivs Inc and they get games for review so they could've cooperated with devs. Has nice 64k tileset (8 zoom levels, 87380 Files, 333 MB), similar to metaforge map but taken from another angle. They look really similar, possibly SN2 devs handed out those to IGN long before release, or there's a tool I am unfamiliar with (not UUU). Uses rectangular vector regions, taken from zone boxes but doesn't show them on the map.

* You can find marker source on any 3rd-party map with Ctrl+F "marker title" in Chrome network console.
* Maps used to have data in a separate json, now it's mostly embedded into html. You can type something like `copy(mapData)` in console to have all data in clipboard in properly formatted json. 

![](https://github.com/user-attachments/assets/91ff3471-7a3d-43df-aeed-bdceb3e7a348)
<br>_Subnatica 2 map, courtesy of /u/DurgeDidNothingWrong ([reddit](https://www.reddit.com/r/subnautica/comments/1tdocnh/unofficial_sn2_map_based_on_map_genie/oly40uc/))_

### Misc

* https://www.reddit.com/r/subnautica/comments/1tqt0uz/subnautica_2_map_in_full_128k_resolution/ (official post)
* https://www.reddit.com/r/subnautica/comments/1tdocnh/unofficial_sn2_map_based_on_map_genie (regions)
* https://gist.github.com/elliotttate/f10daaa59bd9cdc7f608ccd7a1767b2d Guide to Writing UE4SS Mods for Subnautica 2
* https://github.com/maptalks/maptalks.js/issues/2510 - Maptalks disable altitude issue (in progress)
* https://mrchocolateaddict.github.io/Subnautica3DMap/ - Subnautica 3D map in OpenGL ([Source Code](https://github.com/mrchocolateaddict/Subnautica3DMap/)) ([reddit](https://www.reddit.com/r/subnautica/comments/1l5o4iy/spoilers_i_finished_my_webbased_3d_subnautica_map/))
* https://blog.rocketsoup.net/2024/07/16/subnautica-maps/ nice images by rocketsoup (see other maps also)
