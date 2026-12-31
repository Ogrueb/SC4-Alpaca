# Built-in mods

**The features of the DLL mods on this page work in Alpaca, in both builds.** Keep your Plugins folder as it is. Alpaca does not run the DLL files, which patch the original `SimCity 4.exe`; it has their features built in and switches them on as described below. This is the complete list for Alpaca 1.0.6.

The game's **Mods window** shows the same list. For each mod it has three buttons: **Off**, **Built-in** (Alpaca's copy works) and **External** (the mod's own DLL works instead of the copy, where the build can load it). Until you choose, Alpaca goes by the DLLs it finds in Plugins, as described below. The mod's own settings are under its entry. A choice applies from the next start.

A DLL mod that is not on this page does nothing in Alpaca, with one exception: the 32-bit build loads DLL mods that use only the game's own plugin interface, such as SC4 Time Control, from the top level of Plugins only. Keep the original game for the rest. New plugins written for the [extension interface](EXTENSION-INTERFACE.md) load in both builds.

The 64-bit build saves the regional supply of Regional Supply and Demand in the region's folder, as `RegionalSupplyData.dat`. Version 1.0 of the DLL looks for that file in `MySim`, in a folder that normally does not exist, so on the original game and in the 32-bit build the amounts start again each time you start the game.

The **Version** column shows which release of the mod Alpaca's own copy follows. It does not change with the version of the DLL in your Plugins folder. “In part” means that some of that release is not built in; the next column says what.

`SC4A-features.log` in `Documents\SimCity 4` (32-bit build: `SC4A-32-features.log`) lists every built-in feature at each start, on or off, with the reason.

## Always on: fixes

These are on whether or not the DLL is in your Plugins folder. You do not need the DLLs. `CommunityFixes=off` in the settings file switches the whole group off. In the 64-bit build the crash fixes stay on regardless.

| DLL | Version | What Alpaca has built in | Author and source |
| --- | --- | --- | --- |
| `SC4Fix.dll` | rev8 | Prop pox fix, puzzle piece crash fix, DLLs kept loaded at exit | [nsgomez/sc4fix](https://github.com/nsgomez/sc4fix) |
| `SC4DBPFLoading.dll` | 2.2.0, in part | Faster plugin index, loose plugin files in subfolders, long file paths, pack IDs shown in hex. Not built in: its faster decoder and faster file reads | [0xC0000054/sc4-dbpf-loading](https://github.com/0xC0000054/sc4-dbpf-loading) |
| `SC4ResourceLoadingHooks.dll` | 2.0.1 | Exemplar patches applied at load | [0xC0000054/sc4-resource-loading-hooks](https://github.com/0xC0000054/sc4-resource-loading-hooks) |
| `SC4LoadCache.dll` | No numbered release; source of 21 Nov 2026 (`2db6c0d`) | Faster city loads | [caspervg/sc4-load-cache](https://github.com/caspervg/sc4-load-cache) |
| `SC4CrashFixes.dll` | No numbered release; source of 21 Nov 2026 (`158fb32`) | Sound thread crash, two crashes at exit | [caspervg/sc4-crash-fixes](https://github.com/caspervg/sc4-crash-fixes) |
| `SC4SIM.dll`, `SC4SeaportDemandCapFix.dll` | Four fixes only, as in the unreleased 1.13.2. The newest release, 1.4.0, does not have them | Trip capacity by wealth, port upgrades, seaport demand caps, funding sliders | [CAMTeam/SC4-System-Integration-Module](https://github.com/CAMTeam/SC4-System-Integration-Module) |
| `SC4DjemFix.dll` | 0.1.2 | No jagged edges on steep terrain | [caspervg/sc4-djem-fix](https://github.com/caspervg/sc4-djem-fix) |
| `SC4SeasonJumper.dll` | 0.2.0, this fix only | Seasonal props visible at once in their season | [caspervg/sc4-season-jumper](https://github.com/caspervg/sc4-season-jumper) |
| `SC4CPUOptions.dll` | 1.1.0, in part | CPU core and priority settings, simulation tick cap. Not built in: its parallel render cull | [0xC0000054/sc4-cpu-options](https://github.com/0xC0000054/sc4-cpu-options) |
| `SC4GraphicsOptions.dll`, `SC4FullScreen32Bit.dll` | 1.4.1; 1.0 | Resolution, window mode and intro as settings; 32-bit colour in full screen | [0xC0000054/sc4-graphics-options](https://github.com/0xC0000054/sc4-graphics-options) |
| `memo.thumbnail-fix.dll` | 1.0.0 | Region thumbnails drawn whole at high resolutions | [memo33/sc4-thumbnail-fix-dll](https://github.com/memo33/sc4-thumbnail-fix-dll) |
| `memo.transparent-texture-fix.dll` | 1.0.0 | No “water bug” under lots with overlay textures | [memo33/transparent-texture-fix-dll](https://github.com/memo33/transparent-texture-fix-dll) |
| `memo.lua-sandbox.dll` | 1.0.0 | Lua scripts cannot reach files or the shell | [memo33/sc4-lua-sandbox-dll](https://github.com/memo33/sc4-lua-sandbox-dll) |

## On when the DLL is in Plugins: features

Leave the DLL and its ini file in your Plugins folder, at the top level or in a folder inside it. Alpaca sees the file, switches its own copy of the feature on and reads the DLL’s ini settings, beside the DLL or at the top level of Plugins. A settings file that sc4pac installed as `<name>_sc4pacnew.ini` is read when `<name>.ini` is not there. With `Faithful=1` only the top level counts.

| DLL | Version | What Alpaca has built in | Author and source |
| --- | --- | --- | --- |
| `NAM.dll` | 1.4.2 | The Network Addon Mod’s code features, each following its `NAM.ini` switch: RUL2 engine, diagonal streets, no auto-connect, tunnels for street, RHW and light rail, ferry clearance, network slopes, FLEX puzzle pieces, commute loop fix, zones along RHW, vertical path separation, dual-network transit, transport menus, bridge abutments, parallel bridges, RHW on the regional map, keyboard shortcuts | [NAMTeam/nam-dll](https://github.com/NAMTeam/nam-dll) |
| `memo.submenus.dll` | 2.1.2 | Submenus in the build menus | [memo33/submenus-dll](https://github.com/memo33/submenus-dll) |
| `SC4MoreBuildingStyles.dll` | 3.6.1, plus two cheats added after it | Any number of building styles | [0xC0000054/sc4-more-building-styles](https://github.com/0xC0000054/sc4-more-building-styles) |
| `memo.3dcamera.dll` | 1.0.0 | CameraYaw and CameraPitch cheats | [memo33/sc4-3d-camera-dll](https://github.com/memo33/sc4-3d-camera-dll) |
| `memo.better-trains.dll` | 0.6.1 | Each train engine chooses its own cars, their order and its length; rear carriages; long cars stay straight (new in 1.0.2) | [memo33/better-trains-dll](https://github.com/memo33/better-trains-dll) |
| `SC4ExtendedTerrain.dll` | Newer than the 1.0 release: source of 26 Oct 2026, numbered 1.2.0 (`55b826f`) | A terrain type for each region, from the types in `terrain.ini`: type `ExtendedTerrain` in the cheat box on the region screen. Keep `ExtendedTerrainUI.dat` too. Regions keep their choice between Alpaca and the original game (new in 1.0.4) | [0xC0000054/sc4-extended-terrain](https://github.com/0xC0000054/sc4-extended-terrain) |
| `SC4QueryUIHooks.dll` | 2.7.1 | Shift-click copies a lot or flora into the placement tool; extra query window values, its script function and detailed tips (in the 64-bit build since 1.0.6) | [0xC0000054/sc4-query-ui-hooks](https://github.com/0xC0000054/sc4-query-ui-hooks) |
| `SC4DataViewExtensions.dll` | 1.0.1 | Park, landmark and transient aura data views, moisture view | [0xC0000054/sc4-data-view-extensions](https://github.com/0xC0000054/sc4-data-view-extensions) |
| `SC4DataViewHelper.dll` | 1.0.0 | Thicker coverage rings; schools and hospitals flash by state in the data views | [Spamoidutout/SC4DataViewHelper](https://github.com/Spamoidutout/SC4DataViewHelper) |
| `SC4BulldozeExtensions.dll` | 2.0 | Flora-only, network-only and diagonal bulldoze modes | [0xC0000054/sc4-bulldoze-extensions](https://github.com/0xC0000054/sc4-bulldoze-extensions) |
| `SC4LuaExtensions.dll` | 1.5.1 | Extra Lua functions and logging for game scripts | [0xC0000054/sc4-lua-extensions](https://github.com/0xC0000054/sc4-lua-extensions) |
| `SC4AdaptiveLotsDll.dll` | No numbered release; source of 31 Aug 2026 (`09b9c0f`) | Lots that adapt to the network piece under the cursor | [caspervg/sc4-adaptive-lots-dll](https://github.com/caspervg/sc4-adaptive-lots-dll) |
| `AdvancedWaterManagement.dll`, or CAM’s `SC4SIM.dll` | 1.0 | Water building efficiency in the query window, the monthly pump warning, the hover tip and the ScanPumps cheat. With `SC4SIM.dll` it is on unless `SC4SIM.ini` has `[AdvancedWaterManagement] Enabled=false` (new in 1.0.2) | [0xC0000054/sc4-advanced-water-management](https://github.com/0xC0000054/sc4-advanced-water-management) |
| `CustomBudgetDepartments.dll` | 1.1.0 | Budget departments and lines of a building’s own. Built into the 64-bit build; the 32-bit build runs the DLL itself (new in 1.0.2) | [0xC0000054/sc4-custom-budget-departments](https://github.com/0xC0000054/sc4-custom-budget-departments) |
| `SC4CustomOrdinanceHost.dll` | 1.0.1 | Custom ordinances from ordinance exemplars in Plugins. Built into the 64-bit build; the 32-bit build runs the DLL itself (new in 1.0.2) | [0xC0000054/sc4-custom-ordinance-host](https://github.com/0xC0000054/sc4-custom-ordinance-host) |
| `SC4LegalizeGamblingUpgrade.dll` | 1.0.0 | The Legalize Gambling ordinance pays by population and wealth. Built into the 64-bit build; the 32-bit build runs the DLL itself (new in 1.0.2) | [0xC0000054/sc4-legalize-gambling-ordinance-upgrade](https://github.com/0xC0000054/sc4-legalize-gambling-ordinance-upgrade) |
| `SC4RegionalSupplyDemand.dll` | 1.0 | A pool of resources that all cities of a region share, for mods that use it. Built into the 64-bit build; the 32-bit build runs the DLL itself. Keep the mod's `RegionalSupplyDemand.dat` in Plugins (new in 1.0.4) | [0xC0000054/sc4-regional-supply-demand](https://github.com/0xC0000054/sc4-regional-supply-demand) |
| `sc4_netunderbridge.dll` | 4 | Streets, roads and rails can be built and bulldozed below a bridge at least 3 m above the ground, and traffic on each keeps to its own level (new in 1.0.6) | bhmantan ([Saus Tartar on YouTube](https://www.youtube.com/@saus_tartar)) |
| `SC4MoreDemandInfo.dll` | 1.3.2 | 36 more demand, population and tax values for the plugins that show them. The 32-bit build runs the DLL itself when it is at the top level of Plugins (new in 1.0.6) | [0xC0000054/sc4-more-demand-info](https://github.com/0xC0000054/sc4-more-demand-info) |
| `SC4AutoSave.dll` | 1.2.0 | Saves the open city over its own file every few minutes, following `SC4AutoSave.ini`. Built into the 64-bit build; the 32-bit build runs the DLL itself. Alpaca's own autosave, which keeps separate copies, needs no DLL (new in 1.0.6) | [0xC0000054/sc4-auto-save](https://github.com/0xC0000054/sc4-auto-save) |
| `SimCity 4 Extra Cheats Plugin.dll`, `ExtraExtraCheats.dll` | 1.1.1 | The game's own debug cheats (BuildingPlop, LotPlop, Moolah, SimDate, Snow and others; a right click in the cheat box lists them), and four more: SievertBeGone, Chernobyl, UncivilDisobedience and hazmat (new in 1.0.6) | Maxis; simmaster07 (Nelson Gomez), source in [SC4SDK/gzcom-dll](https://github.com/SC4SDK/gzcom-dll) |
| `SC4DisableFpsLimits.dll` | 0.2.3 | No frame-rate caps (always on in the 64-bit build) | [caspervg/sc4-disable-fps-limits](https://github.com/caspervg/sc4-disable-fps-limits) |
| `SC4DisableDemolitionAnimation.dll` | 1.0 | No demolition animation for small buildings | [0xC0000054/sc4-disable-demolition-animation](https://github.com/0xC0000054/sc4-disable-demolition-animation) |
| `SC4DisableLotPlopSmoke.dll` | 1.0 | No smoke when a lot is placed | [0xC0000054/sc4-disable-lot-plop-smoke](https://github.com/0xC0000054/sc4-disable-lot-plop-smoke) |
| `SC4DisableNetworkConstructionSounds.dll` | 1.0 | No construction crew sounds | [0xC0000054/sc4-disable-network-construction-sounds](https://github.com/0xC0000054/sc4-disable-network-construction-sounds) |

Each mod can also be set by hand in the settings file: `<DLL name without .dll>=Off`, `Built-in` or `External` under `[Mods]`, which is what the Mods window writes. Single features have switches under `[Features]`; their names are in the features log. `Faithful=1` makes every feature, the fixes included, follow the DLLs in Plugins as the original would.

Thanks to the authors of these mods. Their work is why these features exist. Alpaca reimplements each feature from the mod's documented behaviour; the links lead to the authors' own projects.
