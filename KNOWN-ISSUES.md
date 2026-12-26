# Known issues

Alpaca 1.0. This list has the accepted limits of the release and what was still open when it was built. To report something that is not here, see [SUPPORT.md](SUPPORT.md).

## Installer

| Issue | What to do |
| --- | --- |
| Windows warns about an unsigned installer | More info, then Run anyway |
| The install takes a few minutes | Wait; most of it is sampling the game’s exe |
| A game in Program Files cannot be written to | Copy the files by hand, as the README says |
| Finding a Steam copy through the registry is untested on a real Steam install | Use `--exe` if the game is not found |
| A SimCity 4.exe already changed by the 4 GB patch is accepted | Nothing |

## 64-bit build

| Issue | What to do |
| --- | --- |
| A city, or a separate power grid within one, that has no power station of its own and lives only on power bought from a neighbour can go dark although the deal is still active (seen after 40 days in one test city; eight other cities did not show it). Reproduced in testing, not yet on Windows. The 32-bit build does not have this | Back up such cities, or play them in the 32-bit build. A power station on that grid should avoid it (from the code, not tested). A fix is planned for 1.0.1 |
| MySim mode: moving a Sim to another house crashes the game when the mouse passes over a house. Reproduced in testing, not yet on Windows. The 32-bit build does not have this | Save first, or do not move Sims. A fix is planned for 1.0.1 |
| Region screen: a very long city name can crash the game when the region is drawn. A name of 113 characters crashed and one of 57 was fine; the limit is not known and may be lower for small cities. Mayor names may do the same (not tested). Reproduced in testing, not yet on Windows. The 32-bit build does not have this | Keep names short. A fix is planned for 1.0.1 |
| Existing DLL mods do not load. Only the [built-in list](BUILT-IN-MODS.md) works, and plugins written for the [extension interface](EXTENSION-INTERFACE.md) | A DLL mod that uses only the game's own plugin interface, such as SC4 Time Control or More Demand Info, loads in the 32-bit build. A DLL mod that patches the original program does nothing in either build unless it is on the built-in list: keep the original game for those |
| Menus and text are stretched at UI scales above 100 %, not redrawn sharp | Use 100 % for the sharpest UI |
| On a 1920x1080 screen the UI scale stops at 150 % | Nothing |
| Only the primary monitor is used | Make the desired monitor primary |
| Building models do not gain detail from true resolution | Optional: `NearerZoomModels` in the settings file borrows the sharper models of the next zoom |
| The intro movies are stretched to the window | `EnableIntroVideo=false` skips them |
| A display change needs a restart | Restart, as in the original |
| Day-to-day simulation can differ slightly from the 32-bit build in long sessions (fire, traffic) | Nothing; cities stay compatible |
| With CAM installed, pollution and development run in a fixed order that can differ from the original’s | Nothing |
| With real trips, cars can still fade in mid-street, where the game places them | Nothing |
| With real trips, a car ends its trip at a tunnel’s mouth and another starts at the far end | Nothing; the stored route jumps across the tunnel |
| With real trips, vehicles that buildings send out themselves have no trip to show; their tip says “Local traffic” | Nothing; the game stores no trip for them |
| With real trips, the densest cities can reach the vehicle limit (four times the original’s), and some new cars are then left out | Nothing, or RealTrips=Off for the original’s traffic |
| Right after a city loads, fewer vehicles have a trip until the traffic simulation finishes its round | Let the city run for some game months |
| The deck shadow of a plain road bridge has slightly stepped edges | Nothing, or RealisticBridgeShadows=off for the original’s plain strip |

## 32-bit build

| Issue | What to do |
| --- | --- |
| It crashes where the original crashes, apart from the built-in community fixes | Use the 64-bit build |
| DLL mods that patch the original program do nothing unless they are on the [built-in list](BUILT-IN-MODS.md). Only DLL mods that use the game's own plugin interface alone load, such as SC4 Time Control and More Demand Info | Keep the original game for other patching DLL mods |
| The original’s 32-bit memory limit applies | Use the 64-bit build for very large plugin folders |
| The game can rarely crash while leaving a city for the region screen. Seen once in five runs of one test, after the city had been saved, and never in 34 sessions on real Windows. The cause is not known yet | Start the game again; the city was saved before the crash when it was seen. If Exception Reports holds a new file, please send it. A fix is planned for 1.0.1 |
| The hardware renderer (DirectX 7) can run very poorly on some modern PCs. Seen on one laptop with integrated AMD graphics; the cause has not been looked into | Choose Renderer: Software in Graphics Options, which ran well on the same PC, or use the 64-bit build |
| In full screen with the hardware renderer, at a higher resolution, on a PC with display scaling above 100 %, most of the picture (everything but the region’s clouds) can be drawn too low. The original game can do the same. Seen on one PC | Not yet confirmed on Windows; expected to help: use 1024x768, or play in a window, or open the exe’s Properties, Compatibility, Change high DPI settings, and set the scaling override to Application. A restart is not expected to help. A fix is planned for 1.0.1 |

## Both builds

| Issue | What to do |
| --- | --- |
| With NAM 50 installed, a red advisor window opens in the city: “Traffic Planners Have Lost The Plot”, saying the correct NAM DLL could not be found (“Required 1.3.0, Installed 1.4.2”). The warning is wrong: the NAM features are on. Seen in the 32-bit build; by the code the 64-bit build does the same | Close the window and play on. A fix is planned for 1.0.1 |
| The window’s close button does nothing on the region screen | Quit from the menu |
| The two “Internet Options” buttons on the region screen do nothing | Nothing; the sites are gone |
| First start asks for your options again | Set them once |
| CPU Options’ parallel culling and some DBPF Loading speedups are not built in | Nothing |
| Releases other than GOG and Steam 1.1.641 are refused | Someone has to provide that exe |
| No software rendering in the 64-bit build. It always draws with Vulkan and does not offer the choice. The 32-bit build has software rendering, as the original | Use the 32-bit build on a PC whose graphics cannot run the 64-bit one |
| The low retaining wall under a slightly raised road may be drawn with the wrong height. Found in the code, not yet seen in play; the original does not have this fault. It affects the picture only | Nothing; a fix is planned for 1.0.1. A picture of it is welcome on the Issues page |
| With the mod Functional Seaports (its file “Demand Simulator Update for Seaports.dat”), seaport trips give industry a tenth of the demand cap relief that the file intends, because Alpaca’s own fix for the same bug is on as well | With that file installed, put `SeaportDemandCapFix=off` under `[Features]` in the settings file (`SC4A.ini`, 32-bit build: `SC4A-32.ini`). Without the file, leave the setting alone. A fix is planned for 1.0.1 |
| Plugin files whose full path is 260 characters or longer are skipped, as in the original without the DBPF Loading mod. With NAM 50 installed by sc4pac into the default Plugins folder, one menu button file is over the limit (299 characters). Found in the code, not yet reproduced on Windows | Keep the Plugins folder and its subfolders on a shorter path. A fix is planned for 1.0.1 |

## Not yet tested

- PCs other than one AMD laptop with integrated Radeon graphics: no Nvidia or Intel GPU and no desktop card has run a build.
- Long sessions on real Windows. The three-hour runs were in the cloud; on the one Windows PC the longest unattended 64-bit run was about 90 minutes, on an earlier build, and no 32-bit session ran longer than about 8 minutes.
- Mod setups beyond NAM, CAM, Submenus and the built-in feature checks.
- Windows 7 and 8. Nothing was run there, so they are not listed as supported.
- The Linux beta on real hardware.
- Real trips on elevated highways and with monorail.
- Bridge shadows on monorail bridges and NAM’s bridges.
