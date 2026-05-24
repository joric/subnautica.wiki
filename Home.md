Welcome to the subnautica wiki! Also see my [Stalker 2](https://github.com/joric/stalker/wiki/) and [Supraworld](https://github.com/joric/supraworld/wiki/) wikis. Also see [Tools](https://github.com/joric/maps/wiki/Tools).

Game updated to 113109 (2026-05-14). Markers from 112084 (2026-05-02) ought to be identical (map data is the same).

* Live demo: https://joric.github.io/subnautica/
* Source code: https://github.com/joric/subnautica/
* Tileset: https://github.com/joric/subnautica2_tileset/

## Usage

* You can rotate the map with RMB. Press R (or click on the compass) twice to reset bearing and switch between 2D and 3D.
* Use crosshair icon in the marker popup to copy coordinates, use UE4SS to enable `XTeleportTo` command.
* You can drag player position marker to your desired position and get directions from it.

## Playthrough

* Search for EssentialZip3 to find the tadpole base key (deepest blackbox in hot caves).
* You can't fix broken Fabricator in lifepod, you need a new one, and weapon upgrade station too.
* Search for ResonatorV2 (Feedback Resonator) blueprints, cure the bloom nodes (only shoot shiny ones). 
* Craft an organic scanner with upgrade tool, repair the turbine, enable alien consoles (middle buttons too).
* Scan Rosetta Stone with a bioscanner to be able to translate alien messages.
* Go to observatory near alien ruins, open the door, press things, see final screen.

## Cheats

* You need to patch UE4SS for the debug console to work in Subnautica 2, see UE4SS section below.
* No way to summon items for now, `spawn <type>` doesn't work in UE4SS.
* `slomo x` - speeds up the game, I use `slomo 8`, `teleport` - teleports to cursor.
* Subnautica 2 FreeCamera Mod (needs SML mod to work): https://www.nexusmods.com/subnautica2/mods/26 
* My UE4SS scripts directory: `SpeedMod.lua` - X to toggle speed (1x <-> 8x), uses `slomo x` command internally.
* `TeleportMod.lua` - Alt+LMB to teleport to cursor, `XTeleportTo` command (`warp x y z` is disabled in Subnautica).

## UE4SS

Install ue4ss to peek object ID and to dump usmap. See https://github.com/joric/SupraTools/wiki how to install ue4ss.

You can try ue4ss LineTraceMod (F3 to get object name). Sadly, no debug console and debug camera is locked. For some reason, in newer games (Subnautica 2 is UE 5.6), ConsoleEnablerMod doesn't work. It appears that when `Engine.ConsoleClass` isn't the default. Using the default console `StaticFindObject("/Script/Engine.Console")` makes it work again.

Other issues, `toggledebugcamera` prints "this command is disabled in the build". It works in code but camera appears locked. My SupraTools debug camera mod still can teleport you to cursor but you can't fly or steer in debug mode. Noclip mods don't work for some reason too, `PlayerController.Pawn:SetActorEnableCollision(false)` doesn't seem to affect player collisions.

* Console-related PR was merged https://github.com/UE4SS-RE/RE-UE4SS/pull/1252
* Looks like `FText_Constructor.lua` isn't needed now, that's cool, text widgets work as is.
* There's a 5.6 version detection patch also: https://github.com/UE4SS-RE/RE-UE4SS/pull/1253

## Development

See scripts directory for the toolset: https://github.com/joric/subnautica/tree/main/scripts

### Markers

* Use [FModelReader.js](https://github.com/joric/subnautica/blob/main/js/FModelReader.js) to write markers and cue4parse to export data https://github.com/joric/CUE4Parse.CLI/wiki

#### Fitting

<details>
<summary>Note that some tilesets need EPSG3857 to load, and converting from meters to LatLng is a non-uniform transform!</summary>

```js
// Lat/Lng to EPSG:3857 meters (Web Mercator)
function latLngToMeters(lat, lng) {
    const R = 6378137;
    const x = lng * (Math.PI / 180) * R;
    const y = Math.log(Math.tan((Math.PI / 4) + (lat * Math.PI / 360))) * R;
    return { x: x, y: y };
}

// EPSG:3857 meters to Lat/Lng
function metersToLatLng(x, y) {
    const R = 6378137;
    const lng = (x / R) * (180 / Math.PI);
    const lat = Math.atan(Math.sinh(y / R)) * (180 / Math.PI);
    return { lat: lat, lng: lng };
}

// Shorter with Leaflet
var meters = L.CRS.EPSG3857.project(L.latLng(lat, lng));
var latLng = L.CRS.EPSG3857.unproject(L.point(x, y));
```
</details>

<details>
<summary>You can also convert meters to any near-affine projection from 3 reference points</summary>

```js
  // 3-point affine system for remapping, if you need to account for shear/rotation
  // projected coordinates are EPSG3857 at zoom 9 [[-1.40625, 1.40611], [0, 0]].
  const pts = [
    { o: [-339087.84375, 428992.875],  p: [-1.03027, 0.72305] }, // locker near lifepod
    { o: [-320234.40625, 401829.5625], p: [-0.97587, 0.80404] }, // locker in the desert
    { o: [-160687.25, 459659.65625],   p: [-0.51508, 0.63151] }, // blackbox under the roof
  ];

  const [p1, p2, p3] = pts;

  const dx1 = p2.o[0] - p1.o[0];
  const dy1 = p2.o[1] - p1.o[1];
  const du1 = p2.p[0] - p1.p[0];
  const dv1 = p2.p[1] - p1.p[1];

  const dx2 = p3.o[0] - p1.o[0];
  const dy2 = p3.o[1] - p1.o[1];
  const du2 = p3.p[0] - p1.p[0];
  const dv2 = p3.p[1] - p1.p[1];

  const det = dx1 * dy2 - dx2 * dy1;

  const M = {
    a: (du1 * dy2 - du2 * dy1) / det,
    b: (dx1 * du2 - dx2 * du1) / det,

    d: (dv1 * dy2 - dv2 * dy1) / det,
    e: (dx1 * dv2 - dx2 * dv1) / det,
  };

  M.c = p1.p[0] - M.a * p1.o[0] - M.b * p1.o[1];
  M.f = p1.p[1] - M.d * p1.o[0] - M.e * p1.o[1];

  L.CRS.Game = L.extend({}, L.CRS.EPSG3857, {
    code: 'Game',
    wrapLng: null,
    wrapLat: null,

    projection: L.extend({}, L.Projection.SphericalMercator, {
      project(latlng) {
        const x = latlng.lng;
        const y = latlng.lat;

        const u = M.a * x + M.b * y + M.c;
        const v = M.d * x + M.e * y + M.f;

        return L.point(
          6378137 * u * Math.PI / 180, // 6378137 is R_EARTH in meters
          6378137 * Math.log(Math.tan(Math.PI / 4 + v * Math.PI / 360))
        );
      },

      unproject(point) {
        const u = point.x / 6378137 * 180 / Math.PI;
        const v = (2 * Math.atan(Math.exp(point.y / 6378137)) - Math.PI / 2) * 180 / Math.PI;

        const uu = u - M.c;
        const vv = v - M.f;

        const invDet = 1 / (M.a * M.e - M.b * M.d);
        const x = (M.e * uu - M.b * vv) * invDet;
        const y = (-M.d * uu + M.a * vv) * invDet;

        return L.latLng(y, x);
      }
    })
  });
```
</details>

### Regions

They are defined poorly. The best course of action I guess is to render heatmaps of biome tags and zone markers, then paint a 32k region map in Photoshop, then autotrace it for TopoJSON, see https://github.com/joric/stalker/wiki#regions

#### VirtualTextures

There are three large streaming textures, similar to stalker 2 UDIM texture, all 1.2gb in DXT5, 16k textures: 

* `SVT_Landscape_Biomes_Color.uasset` (looks like biome mask)
* `SVT_Landscape_Main_Color.uasset` (just gaussian noise)
* `SVT_Landscape_SparsePlains.uasset` (just noise with a hole in the middle)

FModel can't open them because of `multiple pixelformats/colortypes in a single virtual image is not supported`.
Preliminary patch: [rvt.patch](https://gist.github.com/joric/2a4d4ada2317cdd1d60eff8320aa28fa). Or you can simply replace `throw` with `contunue` to skip normals/speculars. The textures don't look like much (they are mostly gaussian noise, if I saved them right), and they all are only 16k (16384x16384 pixels), and the region is tiny so they look really pixelated on a map scale, like 1 pixel per 10m, so they're borderline unusable.

Biomes_Color | Main_Color | Sparse_Plains
---|---|---
![Biomes_Color_r](https://github.com/user-attachments/assets/a96e5808-6369-4f5b-a5db-3ea82965fd50) | ![Main_Color_r](https://github.com/user-attachments/assets/e9338b0e-68fd-4b46-9cd0-1851b84c8fa4) | ![Sparse_Plains_r](https://github.com/user-attachments/assets/4112c5ea-1f0f-4fe9-803b-908c9590fdf9)

The Biomes Color map could hint on the overall map size though, and can be useful for masking and color id sampling.

#### Biomes

We can extract per-mesh biome classification and use that data for biome bounds. For each `StaticMeshActor` in every `L_Main` cell, follow `RootComponent` - `StaticMesh` reference to determine which biome subdirectory the mesh lives in `/Game/Art/Environment/Biome/<BiomeName>`. It's really not too precise though, as there's no clear separation between biomes.

#### Zones

The zones can be built from `UWEBoxWorldZone` box components. Each one references a `UWEWorldRegionDataAsset` whose `RegionTag` looks like `WorldPopulation.Region.CoralGardens.Plateaus`. It's not too precise as well, just a bunch of rectangles.

### Tileset

I used tile capture for Unity games (see https://github.com/joric/windlands/wiki/) but not in UE, so it's still in progress.

There are two ways to capture tileset images in UE5, `HighResShot` from console, and `ExportRenderTarget` API (better).

* Script: https://github.com/joric/subnautica/tree/main/scripts/ue4ss/Mods/SubTools/Scripts/TileCaptureRT.lua

TL;DR: you use `r.Fog 0` to disable fog, `r.Water.WaterMesh.Enabled 0` in console to disable water.
Then you create a `SceneCapture2D` capture class and RT with `CreateRenderTarget2D`. 
Then move the actor and call `ExportRenderTarget` to save the tile.
The problem is that streaming is slow and you have to move the pawn along with the capture class to load chunks.

* Use `r.TonemapperGamma 10` to boost the brightness (may need `r.EyeAdaptationQuality 0`).
* `wp.Runtime.OverrideRuntimeSpatialHashLoadingRange -grid=0 -range=500000` supposedly forces chunk loading.
* `wp.Runtime.ToggleDrawRuntimeHash2D` to debug chunk loading

UE4SS Discord, https://discord.com/channels/1148976194050605066/1148977145171943587/1505041999399489688

Disabling effects for capturing in UE4SS:

```lua
FindFirstOf("WaterBodyOceanComponent").SetHiddenInGame(bHide, true)
FindFirstOf("ExponentialHeightFogComponent").SetHiddenInGame(bHide, true)
```
Also see [ToggleEffects.lua](https://github.com/joric/subnautica/blob/main/scripts/ue4ss/Mods/SubTools/Scripts/ToggleEffects.lua) (Press Alt+E to toggle). This is where I tried to set time of the day and fix the lighting.

These were taken with [TileCaptureRT.lua](https://github.com/joric/subnautica/blob/main/scripts/ue4ss/Mods/SubTools/Scripts/TileCaptureRT.lua) (real resolution 8k). Used `r.TonemapperGamma N` and `slomo N` to adjust sun position.

lifepod | planetary | turbine
---|---|---
![lifepod](https://github.com/user-attachments/assets/50caf09e-7441-4cc3-90c9-8221d498f3a7)|![planetary](https://github.com/user-attachments/assets/82d910ee-b20e-4978-953b-7c34c69b16f8)|![turbine](https://github.com/user-attachments/assets/d71a1430-92b1-407f-b93c-b002335d41fe)

Also, try capturing at Epic graphics settings. The picture changes a LOT (you can remove vignetting with `CaptureSource = 3`).

* Added CaptureV1 tileset in its own repository, see https://joric.github.io/subnautica2_tileset/
* Also added to the base map, https://joric.github.io/subnautica/

If you know how to capture the map with better quality (load chunks and geometry reliably), write me at the [issues](https://github.com/joric/subnautica/issues) section.

## References

### Maps

In order of stumbling upon/budget/marketing/whatever. Maps started popping up at May 14 2026 (immedially after the official release date, out of respect for devs, but they were made earlier, 112084 build from 2026-05-02 has the same data).

* You can find marker source on any 3rd-party map with Ctrl+F "marker title" in Chrome network console.
* Maps used to have data in a separate json, now they become shit and it's mostly embedded into html. Don't worry you can just type something like `copy(mapData)` in console and you have all data in clipboard in properly formatted json. 

#### Mapgenie.io

* https://mapgenie.io/subnautica-2/maps/world - uses Mapbox, 64k (8..16), watermarked tileset, EPSG3857 CRS. ([reddit](https://redd.it/1te1vx8))

Belongs to IGN / ZiffDaivs Inc. Has nice 64k tileset (8 zoom levels, 87380 Files, 333 MB), similar to metaforge map but taken from another angle. Wondering how they get those, they look really similar, probably SN2 devs handed out those to IGN long before release or there's a tool I am unfamiliar with (no, it's not UUU). Uses primitive rectangular vector regions, taken from zone boxes (the game doesn't really have a detailed region map).

#### Other Maps

* https://subnautica2.gg/map - uses MapLibre. Mapgenie tileset. Shows directions. Has items database. ([reddit](https://redd.it/1tfp5nu))
* https://wand.com/maps/subnautica-2/proteus - uses Mapbox, 32k (0..6) custom tileset. Can rotate. Multilingual. ([reddit](https://redd.it/1te1vx8))
* https://metaforge.app/subnautica-2/map/main - interesting tileset (tilted), zoom 0-8, looks like 32k to 64k upscale.
* https://wikily.gg/subnautica-2/maps/ - lots of game data and possible opensource later https://github.com/wikily-gg

### Issues

* https://github.com/maptalks/maptalks.js/issues/2510 - Maptalks disable altitude issue (in progress)
