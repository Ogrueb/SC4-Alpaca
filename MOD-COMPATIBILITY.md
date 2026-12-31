# Mods tested on the 64-bit build

Every mod set in the table works on the 64-bit build.

- **Update to version 1.0.6** if you use the full Network Addon Mod, CAM, Query UI Hooks or More Demand Info.
- **One feature does nothing:** CAM’s power poles, in either build.
- **Tested mostly on Linux.** On a Windows PC, the full NAM, and NAM with CAM, had a short try with no trouble seen. The other sets have not been tested on Windows yet.

## Mod sets

| Mod set | Version tested | Result | Good to know |
| --- | --- | --- | --- |
| Network Addon Mod, full install | 50 | Works from version 1.0.6 | Earlier versions read past the end of one bridge’s data when a city loads. |
| Network Addon Mod Lite | 4 | Works |  |
| Colossus Addon Mod (CAM) with its ordinances | 3.1.1, ordinances 3.3 | Works, one feature missing | Its power poles have no effect. Before version 1.0.6, its water tower and casino query windows show placeholder text instead of values. |
| SC4 System Integration Module (SIM) | 4.0.1 | Works, one feature missing | Its power pole feature does nothing. |
| Submenus | 2.1.2 | Works |  |
| BSC Common Dependencies Pack | V9e | Works |  |
| mattb325: Commercial W2W and Residential Multi-Unit collections | sc4pac, December 2026 | Works | The residential buildings were seen to grow. |
| Tag One: Industrial and Commercial collections | sc4pac, December 2026 | Works | The buildings were seen to grow. |
| Appalachian Terrain Mod | 3.1 | Works |  |
| All of the above in one Plugins folder | As above | Works | 1.6 GB of plugins. |
| SimPeg Agricultural Mod (SPAM), full version | 2.0, with MTP Super Pack 1.5 | Works | Tested with the full NAM. Its crops and farm buildings were seen to grow on new farm zones. |
| Industrial Revolution Mod (IRM), version without CAM | 2.0.0 | Works | Tested with the full NAM. Its factories were seen to grow. |

## What to do

- **Leave your Plugins folder as it is.** The features of the DLL mods listed under Details are built in. When a mod’s DLL is in Plugins, Alpaca switches its built-in copy on by default. You can switch any of them on or off yourself in the game’s Mods window.
- **Back up before you remove mods.** Cities that were played and saved with a set also opened after the whole set was removed. This checks that the city opens, not that everything in it still works.

## Details

### Fixed in version 1.0.6

| Affects | What was wrong |
| --- | --- |
| Everyone, with or without mods | Dragging a fire or police dispatch marker crashed the 64-bit build. |
| Full NAM | Loading a city read past the end of the data for one of its bridges. Most players would not have noticed anything. |
| Query UI Hooks 2.7.1, and so CAM | The extra values it adds to query windows were missing, so CAM’s water tower and casino query windows showed placeholder text instead of the values. They are now built in. |
| More Demand Info 1.3.2 | The 64-bit build ignored the DLL. Its extra demand, population and tax values are now built in. |

### DLL mods used in these tests

Their features are built in. In these tests they were switched on by the DLL in Plugins.

| DLL mod | Version |
| --- | --- |
| NAM | 1.3.1 |
| Submenus | 2.1.2 |
| Lua Extensions | 1.5.1 |
| Lua Sandbox | 1.0.0 |
| Transparent Texture Fix | 1.0.0 |
| Custom Budget Departments | 1.1 |
| Legalize Gambling Upgrade | 1.0.0 |
| Startup Performance Optimization | 2.2 |
| More Building Styles | 3.6.1 |
| 3D Camera | 1.0.0 |
| Data View Extensions | 1.0.1 |
| Resource Loading Hooks |  |
| Advanced Water Management |  |

### How it was tested

The mods were tested in several combinations. Cities opened, were played by an automatic tester, were saved, and opened again. That came to about 1,100 automatic play sessions and more than 650 saves, plus cities played on for 1,200 to 1,500 days. All of it ran in a test version of the 64-bit build on Linux.
