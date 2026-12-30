# Known issues

Alpaca 1.0.5. This list has the accepted limits of the release and what was still open when it was built. To report something that is not here, see [SUPPORT.md](SUPPORT.md).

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
| A DLL mod that is not on the [built-in list](BUILT-IN-MODS.md) does nothing. The features of the mods on the list (NAM, Submenus, More Building Styles and others, 36 in all) work | A DLL mod that uses only the game's own plugin interface, such as SC4 Time Control or More Demand Info, loads in the 32-bit build. Keep the original game for other DLL mods |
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
| A city with a damaged file is refused with “Error loading city”, also when the original game or an earlier version opens it with parts missing | Restore a backup, or try a copy of the region in the 32-bit build |
| Dragging a fire or police dispatch marker that is already on the map can crash the game, with or without mods. Fixed for the next release | Leave a placed marker where it is |
| With real trips, the game can crash after you click a car with the normal query button, while the car’s route is showing and time is running. A fix is planned for the next release | Use the route query button to look at a car’s trip, or turn real trips off with `RealTrips=Off` under `[GraphicsOptions]` in `SC4A.ini` |
| When a riot breaks out, the game can crash, with or without mods. Fixed for the next release | Save often, and keep the mayor rating up in every part of the city: riots start where it is very low. The 32-bit build does not have this bug |
| The deck shadow of a plain road bridge has slightly stepped edges | Nothing, or RealisticBridgeShadows=off for the original’s plain strip |

## 32-bit build

| Issue | What to do |
| --- | --- |
| It crashes where the original crashes, apart from the built-in community fixes | Use the 64-bit build |
| A DLL mod that is not on the [built-in list](BUILT-IN-MODS.md) does nothing, unless it uses only the game's own plugin interface, such as SC4 Time Control and More Demand Info. The features of the mods on the list work | Keep the original game for other DLL mods |
| The original’s 32-bit memory limit applies | Use the 64-bit build for very large plugin folders |
| The hardware renderer (DirectX 7) can run poorly on some modern PCs, as the original does: on one laptop with integrated AMD graphics, at 1024x768 full screen, it was level with the original game, and the software renderer was faster when zoomed in (60 frames a second against 39 to 47). The 32-bit build is performance-optimized since 1.0.3; in our own tests its game code uses about 1.2 times the original’s processor time per frame, which has not been measured on a PC yet | Choose Renderer: Software in Graphics Options, or use the 64-bit build |
| My Sim mode: a click elsewhere does not redirect a Sim who is already on the way, and the U-Drive button does nothing unless the Sim is at home, at work or driving a car. The original game does the same | Pick up the destination pin by its head and put it down in the new place, or use the 64-bit build, which redirects on a click and greys out the button when it can't be used |
| Renaming a city by changing only its capitals (“Oak” to “OAK”) deletes the city at the next save. The original game does the same | Rename it to something different first, save, then rename it to the name you want. Or use the 64-bit build |
| A save that cannot finish (full disk, crash, power cut) can leave the city’s file missing or empty, or damage neighbouring cities. The original game saves the same way | Keep a backup of your regions, or use the 64-bit build. If `City - Name.sc4` is missing or empty and `City - Name.sc4_` lies beside it, close the game, move the empty file away and rename the other one to `.sc4` |
| A city with a damaged file can open as a new, empty city; saving it replaces the damaged file. The original game does the same | Leave without saving and restore a backup, or use the 64-bit build, which refuses the damaged city |
| The regional supply of Regional Supply and Demand 1.0 is not kept after you quit, as on the original game | Use the 64-bit build for a region that depends on it |

## Both builds

| Issue | What to do |
| --- | --- |
| The window’s close button does nothing on the region screen | Quit from the menu |
| The two “Internet Options” buttons on the region screen do nothing | Nothing; the sites are gone |
| First start asks for your options again | Set them once |
| CPU Options’ parallel culling and some DBPF Loading speedups are not built in | Nothing |
| Releases other than GOG and Steam 1.1.641 are refused | Someone has to provide that exe |
| No software rendering in the 64-bit build. It always draws with Vulkan and does not offer the choice. The 32-bit build has software rendering, as the original | Use the 32-bit build on a PC whose graphics cannot run the 64-bit one |

## Not yet tested

- The Linux beta on real hardware, beyond what players have reported.
- Windows PCs other than one AMD laptop with integrated Radeon graphics: we have not run a build on an Nvidia or Intel GPU or a desktop card.
- Long sessions on real Windows. The three-hour runs were in the cloud; on the one Windows PC the longest unattended 64-bit run was about 90 minutes, on an earlier build, and no 32-bit session ran longer than about 8 minutes.
- Mod setups beyond NAM, CAM, Submenus and the built-in feature checks.
- Windows 7 and 8. Nothing was run there, so they are not listed as supported.
- Real trips on elevated highways and with monorail.
- Bridge shadows on monorail bridges and NAM’s bridges.
