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
| Roads that end up high above the ground, such as beside or across a very deep pit, can crash the game when the road is built or the ground near it is changed. Seen in testing when ground was raised beside roads next to 60 m deep pits; not yet confirmed on Windows. The 32-bit build is not affected | Save before building or terraforming there. A fix is planned for 1.0.2 |
| A DLL mod that is not on the [built-in list](BUILT-IN-MODS.md) does nothing. The features of the mods on the list (NAM, Submenus, More Building Styles and others, 30 in all) work | A DLL mod that uses only the game's own plugin interface, such as SC4 Time Control or More Demand Info, loads in the 32-bit build. Keep the original game for other DLL mods |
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
| A DLL mod that is not on the [built-in list](BUILT-IN-MODS.md) does nothing, unless it uses only the game's own plugin interface, such as SC4 Time Control and More Demand Info. The features of the mods on the list work | Keep the original game for other DLL mods |
| With `SC4CustomOrdinanceHost.dll` or `SC4LegalizeGamblingUpgrade.dll` installed, custom ordinances and the Legalize Gambling upgrade are saved empty in the city file. In 1.0 and 1.0.1 | Play cities that use these two mods in the original game until 1.0.2, which fixes it |
| The original’s 32-bit memory limit applies | Use the 64-bit build for very large plugin folders |
| The game can rarely crash while leaving a city for the region screen. Seen once in five runs of one test, after the city had been saved, and never in 34 sessions on real Windows. The cause is not known yet | Start the game again; the city was saved before the crash when it was seen. If Exception Reports holds a new file, please send it. A fix is planned for 1.0.1 |
| The hardware renderer (DirectX 7) can run poorly on some modern PCs, as the original does: on one laptop with integrated AMD graphics, at 1024x768 full screen, it was level with the original game, and the software renderer was faster when zoomed in (60 frames a second against 39 to 47). In a window, Alpaca changed zoom at about half the original’s speed in one run each; the cause is not known. Larger sizes were not timed | Choose Renderer: Software in Graphics Options, or use the 64-bit build |

## Linux beta

| Issue | What to do |
| --- | --- |
| With about 950 or more files in the Plugins folders, the region opens without its terrain and cities, and the screen can stay black longer at the start. In 1.0 and 1.0.1. Found in testing without a real graphics card | Start the game from the `Apps` folder with `ulimit -n $(ulimit -Hn); ./SC4A`. Do not save a city if the region opens without its terrain. A fix is planned for 1.0.2 |

## Both builds

| Issue | What to do |
| --- | --- |
| A built-in mod feature stays off when its DLL sits in a subfolder of Plugins | Put the DLL and its ini file at the top level of Plugins. `SC4A-features.log` shows which features are on |
| The window’s close button does nothing on the region screen | Quit from the menu |
| The two “Internet Options” buttons on the region screen do nothing | Nothing; the sites are gone |
| First start asks for your options again | Set them once |
| CPU Options’ parallel culling and some DBPF Loading speedups are not built in | Nothing |
| Releases other than GOG and Steam 1.1.641 are refused | Someone has to provide that exe |
| No software rendering in the 64-bit build. It always draws with Vulkan and does not offer the choice. The 32-bit build has software rendering, as the original | Use the 32-bit build on a PC whose graphics cannot run the 64-bit one |

## Not yet tested

- PCs other than one AMD laptop with integrated Radeon graphics: no Nvidia or Intel GPU and no desktop card has run a build.
- Long sessions on real Windows. The three-hour runs were in the cloud; on the one Windows PC the longest unattended 64-bit run was about 90 minutes, on an earlier build, and no 32-bit session ran longer than about 8 minutes.
- Mod setups beyond NAM, CAM, Submenus and the built-in feature checks.
- Windows 7 and 8. Nothing was run there, so they are not listed as supported.
- The Linux beta on real hardware.
- Real trips on elevated highways and with monorail.
- Bridge shadows on monorail bridges and NAM’s bridges.
