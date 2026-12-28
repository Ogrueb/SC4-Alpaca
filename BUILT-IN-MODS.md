# Built-in mods

**The features of the DLL mods on this page work in Alpaca, in both builds.** Keep your Plugins folder as it is. Alpaca does not run the DLL files, which patch the original `SimCity 4.exe`; it has their features built in and switches them on as described below. This is the complete list for Alpaca 1.0.5.

A DLL mod that is not on this page does nothing in Alpaca, with one exception: the 32-bit build loads DLL mods that use only the game's own plugin interface, such as SC4 Time Control and More Demand Info, from the top level of Plugins only. Keep the original game for the rest. New plugins written for the [extension interface](EXTENSION-INTERFACE.md) load in both builds.

The 64-bit build saves the regional supply of Regional Supply and Demand in the region's folder, as `RegionalSupplyData.dat`. Version 1.0 of the DLL looks for that file in `MySim`, in a folder that normally does not exist, so on the original game and in the 32-bit build the amounts start again each time you start the game.

`SC4A-features.log` in `Documents\SimCity 4` (32-bit build: `SC4A-32-features.log`) lists every built-in feature at each start, on or off, with the reason.

## Always on: fixes

These are on whether or not the DLL is in your Plugins folder. You do not need the DLLs. `CommunityFixes=off` in the settings file switches the whole group off. In the 64-bit build the crash fixes stay on regardless.

| DLL | What Alpaca has built in | Author and source |
| --- | --- | --- |
| `SC4Fix.dll` | Prop pox fix, puzzle piece crash fix, DLLs kept loaded at exit | [nsgomez/sc4fix](https://github.com/nsgomez/sc4fix) |
| `SC4DBPFLoading.dll` | Faster plugin index, loose plugin files in subfolders, long file paths, pack IDs shown in hex. Not built in: its faster decoder | [0xC0000054/sc4-dbpf-loading](https://github.com/0xC0000054/sc4-dbpf-loading) |
| `SC4ResourceLoadingHooks.dll` | Exemplar patches applied at load | [0xC0000054/sc4-resource-loading-hooks](https://github.com/0xC0000054/sc4-resource-loading-hooks) |
| `SC4LoadCache.dll` | Faster city loads | [caspervg/sc4-load-cache](https://github.com/caspervg/sc4-load-cache) |
| `SC4CrashFixes.dll` | Sound thread crash, two crashes at exit | [caspervg/sc4-crash-fixes](https://github.com/caspervg/sc4-crash-fixes) |
| `SC4SIM.dll`, `SC4SeaportDemandCapFix.dll` | Trip capacity by wealth, port upgrades, seaport demand caps, funding sliders | [CAMTeam/SC4-System-Integration-Module](https://github.com/CAMTeam/SC4-System-Integration-Module) |
| `SC4DjemFix.dll` | No jagged edges on steep terrain | [caspervg/sc4-djem-fix](https://github.com/caspervg/sc4-djem-fix) |
| `SC4SeasonJumper.dll` | Seasonal props visible at once in their season | [caspervg/sc4-season-jumper](https://github.com/caspervg/sc4-season-jumper) |
| `SC4CPUOptions.dll` | CPU core and priority settings, simulation tick cap. Not built in: its parallel render cull | [0xC0000054/sc4-cpu-options](https://github.com/0xC0000054/sc4-cpu-options) |
| `SC4GraphicsOptions.dll`, `SC4FullScreen32Bit.dll` | Resolution, window mode and intro as settings; 32-bit colour in full screen | [0xC0000054/sc4-graphics-options](https://github.com/0xC0000054/sc4-graphics-options) |
| `memo.thumbnail-fix.dll` | Region thumbnails drawn whole at high resolutions | [memo33/sc4-thumbnail-fix-dll](https://github.com/memo33/sc4-thumbnail-fix-dll) |
| `memo.transparent-texture-fix.dll` | No “water bug” under lots with overlay textures | [memo33/transparent-texture-fix-dll](https://github.com/memo33/transparent-texture-fix-dll) |
| `memo.lua-sandbox.dll` | Lua scripts cannot reach files or the shell | [memo33/sc4-lua-sandbox-dll](https://github.com/memo33/sc4-lua-sandbox-dll) |

## On when the DLL is in Plugins: features

Leave the DLL and its ini file in your Plugins folder, at the top level or in a folder inside it. Alpaca sees the file, switches its own copy of the feature on and reads the DLL’s ini settings, beside the DLL or at the top level of Plugins. A settings file that sc4pac installed as `<name>_sc4pacnew.ini` is read when `<name>.ini` is not there. With `Faithful=1` only the top level counts.

| DLL | What Alpaca has built in | Author and source |
| --- | --- | --- |
| `NAM.dll` | The Network Addon Mod’s code features, each following its `NAM.ini` switch: RUL2 engine, diagonal streets, no auto-connect, tunnels for street, RHW and light rail, ferry clearance, network slopes, FLEX puzzle pieces, commute loop fix, zones along RHW, vertical path separation, dual-network transit, transport menus, bridge abutments, parallel bridges, RHW on the regional map, keyboard shortcuts | [NAMTeam/nam-dll](https://github.com/NAMTeam/nam-dll) |
| `memo.submenus.dll` | Submenus in the build menus | [memo33/submenus-dll](https://github.com/memo33/submenus-dll) |
| `SC4MoreBuildingStyles.dll` | Any number of building styles | [0xC0000054/sc4-more-building-styles](https://github.com/0xC0000054/sc4-more-building-styles) |
| `memo.3dcamera.dll` | CameraYaw and CameraPitch cheats | [memo33/sc4-3d-camera-dll](https://github.com/memo33/sc4-3d-camera-dll) |
| `memo.better-trains.dll` | Each train engine chooses its own cars, their order and its length; rear carriages; long cars stay straight (new in 1.0.2) | [memo33/better-trains-dll](https://github.com/memo33/better-trains-dll) |
| `SC4ExtendedTerrain.dll` | A terrain type for each region, from the types in `terrain.ini`: type `ExtendedTerrain` in the cheat box on the region screen. Keep `ExtendedTerrainUI.dat` too. Regions keep their choice between Alpaca and the original game (new in 1.0.4) | [0xC0000054/sc4-extended-terrain](https://github.com/0xC0000054/sc4-extended-terrain) |
| `SC4QueryUIHooks.dll` | Shift-click copies a lot or flora into the placement tool; extra query window values | [0xC0000054/sc4-query-ui-hooks](https://github.com/0xC0000054/sc4-query-ui-hooks) |
| `SC4DataViewExtensions.dll` | Park, landmark and transient aura data views, moisture view | [0xC0000054/sc4-data-view-extensions](https://github.com/0xC0000054/sc4-data-view-extensions) |
| `SC4DataViewHelper.dll` | Thicker coverage rings; schools and hospitals flash by state in the data views | [Spamoidutout/SC4DataViewHelper](https://github.com/Spamoidutout/SC4DataViewHelper) |
| `SC4BulldozeExtensions.dll` | Flora-only, network-only and diagonal bulldoze modes | [0xC0000054/sc4-bulldoze-extensions](https://github.com/0xC0000054/sc4-bulldoze-extensions) |
| `SC4LuaExtensions.dll` | Extra Lua functions and logging for game scripts | [0xC0000054/sc4-lua-extensions](https://github.com/0xC0000054/sc4-lua-extensions) |
| `SC4AdaptiveLotsDll.dll` | Lots that adapt to the network piece under the cursor | [caspervg/sc4-adaptive-lots-dll](https://github.com/caspervg/sc4-adaptive-lots-dll) |
| `AdvancedWaterManagement.dll`, or CAM’s `SC4SIM.dll` | Water building efficiency in the query window, the monthly pump warning, the hover tip and the ScanPumps cheat. With `SC4SIM.dll` it is on unless `SC4SIM.ini` has `[AdvancedWaterManagement] Enabled=false` (new in 1.0.2) | [0xC0000054/sc4-advanced-water-management](https://github.com/0xC0000054/sc4-advanced-water-management) |
| `CustomBudgetDepartments.dll` | Budget departments and lines of a building’s own. Built into the 64-bit build; the 32-bit build runs the DLL itself (new in 1.0.2) | [0xC0000054/sc4-custom-budget-departments](https://github.com/0xC0000054/sc4-custom-budget-departments) |
| `SC4CustomOrdinanceHost.dll` | Custom ordinances from ordinance exemplars in Plugins. Built into the 64-bit build; the 32-bit build runs the DLL itself (new in 1.0.2) | [0xC0000054/sc4-custom-ordinance-host](https://github.com/0xC0000054/sc4-custom-ordinance-host) |
| `SC4LegalizeGamblingUpgrade.dll` | The Legalize Gambling ordinance pays by population and wealth. Built into the 64-bit build; the 32-bit build runs the DLL itself (new in 1.0.2) | [0xC0000054/sc4-legalize-gambling-ordinance-upgrade](https://github.com/0xC0000054/sc4-legalize-gambling-ordinance-upgrade) |
| `SC4RegionalSupplyDemand.dll` | A pool of resources that all cities of a region share, for mods that use it. Built into the 64-bit build; the 32-bit build runs the DLL itself. Keep the mod's `RegionalSupplyDemand.dat` in Plugins (new in 1.0.4) | [0xC0000054/sc4-regional-supply-demand](https://github.com/0xC0000054/sc4-regional-supply-demand) |
| `SC4DisableFpsLimits.dll` | No frame-rate caps (always on in the 64-bit build) | [caspervg/sc4-disable-fps-limits](https://github.com/caspervg/sc4-disable-fps-limits) |
| `SC4DisableDemolitionAnimation.dll` | No demolition animation for small buildings | [0xC0000054/sc4-disable-demolition-animation](https://github.com/0xC0000054/sc4-disable-demolition-animation) |
| `SC4DisableLotPlopSmoke.dll` | No smoke when a lot is placed | [0xC0000054/sc4-disable-lot-plop-smoke](https://github.com/0xC0000054/sc4-disable-lot-plop-smoke) |
| `SC4DisableNetworkConstructionSounds.dll` | No construction crew sounds | [0xC0000054/sc4-disable-network-construction-sounds](https://github.com/0xC0000054/sc4-disable-network-construction-sounds) |

Each feature can also be set by hand under `[Features]` in the settings file or in the game’s Mods window; the names are in the features log. `Faithful=1` makes every feature, the fixes included, follow the DLLs in Plugins as the original would.

Thanks to the authors of these mods. Their work is why these features exist. Alpaca reimplements each feature from the mod's documented behaviour; the links lead to the authors' own projects.
