# Built-in mods

DLL mods patch the original `SimCity 4.exe` and cannot patch Alpaca. Alpaca has the features of the DLLs below built in instead. This is the complete list for Alpaca 1.0. An existing DLL mod that is not listed does nothing in the 64-bit build. New plugins written for the [extension interface](EXTENSION-INTERFACE.md) load in both builds.

`SC4A-features.log` in `Documents\SimCity 4` (32-bit build: `SC4A-32-features.log`) lists every built-in feature at each start, on or off, with the reason.

## Always on: fixes

These are on whether or not the DLL is in your Plugins folder. You do not need the DLLs. `CommunityFixes=off` in the settings file switches the whole group off.

| DLL | What Alpaca has built in |
| --- | --- |
| `SC4Fix.dll` | Prop pox fix, puzzle piece crash fix, DLLs kept loaded at exit |
| `SC4DBPFLoading.dll` | Faster plugin scan, long file paths |
| `SC4ResourceLoadingHooks.dll` | Exemplar patches applied at load |
| `SC4LoadCache.dll` | Faster city loads |
| `SC4CrashFixes.dll` | Sound thread crash, two crashes at exit |
| `SC4SIM.dll`, `SC4SeaportDemandCapFix.dll` | Trip capacity by wealth, port upgrades, seaport demand caps, funding sliders |
| `SC4DjemFix.dll` | No jagged edges on steep terrain |
| `SC4SeasonJumper.dll` | Seasonal props visible at once in their season |
| `SC4CPUOptions.dll` | CPU core and priority settings, simulation tick cap |
| `SC4GraphicsOptions.dll`, `SC4FullScreen32Bit.dll` | Resolution, window mode and intro as settings; 32-bit colour in full screen |
| `memo.thumbnail-fix.dll` | Region thumbnails drawn whole at high resolutions |
| `memo.transparent-texture-fix.dll` | No “water bug” under lots with overlay textures |
| `memo.lua-sandbox.dll` | Lua scripts cannot reach files or the shell |

## On when the DLL is in Plugins: features

Leave the DLL and its ini file in your Plugins folder. Alpaca sees the file, switches its own copy of the feature on and reads the DLL’s ini settings.

| DLL | What Alpaca has built in |
| --- | --- |
| `NAM.dll` | The Network Addon Mod’s code features, each following its `NAM.ini` switch: RUL2 engine, diagonal streets, no auto-connect, tunnels for street, RHW and light rail, ferry clearance, network slopes, FLEX puzzle pieces, commute loop fix, zones along RHW, vertical path separation, dual-network transit, transport menus, bridge abutments, parallel bridges, RHW on the regional map, keyboard shortcuts |
| `memo.submenus.dll` | Submenus in the build menus |
| `SC4MoreBuildingStyles.dll` | Any number of building styles |
| `memo.3dcamera.dll` | CameraYaw and CameraPitch cheats |
| `SC4QueryUIHooks.dll` | Shift-click copies a lot or flora into the placement tool; extra query window values |
| `SC4DataViewExtensions.dll` | Park, landmark and transient aura data views, moisture view |
| `SC4DataViewHelper.dll` | Thicker coverage rings; schools and hospitals flash by state in the data views |
| `SC4BulldozeExtensions.dll` | Flora-only, network-only and diagonal bulldoze modes |
| `SC4LuaExtensions.dll` | Extra Lua functions and logging for game scripts |
| `SC4AdaptiveLotsDll.dll` | Lots that adapt to the network piece under the cursor |
| `AdvancedWaterManagement.dll` | Water building efficiency in the query window |
| `SC4DisableFpsLimits.dll` | No frame-rate caps (always on in the 64-bit build) |
| `SC4DisableDemolitionAnimation.dll` | No demolition animation for small buildings |
| `SC4DisableLotPlopSmoke.dll` | No smoke when a lot is placed |
| `SC4DisableNetworkConstructionSounds.dll` | No construction crew sounds |

Each feature can also be set by hand under `[Features]` in the settings file; the names are in the features log. `Faithful=1` makes every feature, the fixes included, follow the DLLs in Plugins as the original would.

Thanks to the authors of these mods. Their work is why these features exist.
