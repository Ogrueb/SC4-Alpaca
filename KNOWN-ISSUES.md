# Known issues

Alpaca 1.0.6. This list has the accepted limits of the release and what was still open when it was built. To report something that is not here, see [SUPPORT.md](SUPPORT.md).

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
| A DLL mod that is not on the [built-in list](BUILT-IN-MODS.md) does nothing. The features of the mods on the list (NAM, Submenus, More Building Styles and others, 41 in all) work | A DLL mod that uses only the game's own plugin interface, such as SC4 Time Control, loads in the 32-bit build. Keep the original game for other DLL mods |
| At UI scales above 100 %, menu text is drawn sharp, but icons and window frames are enlarged through a sharpening filter, and signs and labels in the city and the loading screen are stretched | Use 100 % for the sharpest UI |
| A choice in the Mods window applies from the next start | Restart the game |
| The External choice in the Mods window works only for a mod whose DLL the build can load: the 64-bit build cannot load today's 32-bit DLLs | Choose Built-in |
| While the camera follows a trip, the date stands still | Nothing; it goes on when the trip ends or you move the view yourself |
| A followed trip shows cars, trucks, walkers, buses and trains above ground. Where it goes on by subway or ferry, a note says so and the camera stops there | Nothing |
| With real trips, a train ends its trip at an elevated station and another begins behind it | Nothing; the track has no path through the station |
| The game has no button to go back to an autosave copy | Leave the city, keep its file elsewhere, and copy the autosave from `Documents\SimCity 4\Autosaves\<region>` over it under the city file's name |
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
| Touch controls are new, experimental and off by default. They were tested mostly with scripted fingers, and on one real touch screen (Windows; not the newest parts: Place, the region view, the touch keyboard) | Switch on "Touch screen" on the Options tab of the Mods window and restart. Set it back to Off if something is wrong |
| With touch controls, a pinch zooms in steps, and the region view does not zoom | Nothing; the game draws the city at five fixed sizes and the region at one |
| U-Drive cannot be steered by touch | Use a keyboard |
| On a phone-sized screen the buttons are too small to touch | Nothing yet; use a tablet or a PC |
| Windows may not show its touch keyboard when a text field is tapped, for example while a real keyboard is attached | Open it from the taskbar. `[Touch] Keyboard=false` in the settings file stops the game from asking |
| On Linux, the touch keyboard has not been tried with any desktop | Use a real keyboard |
| On Linux, the game does not fill the screen at a UI scale above 100 % | Use 100 % |
| The deck shadow of a plain road bridge has slightly stepped edges | Nothing, or RealisticBridgeShadows=off for the original’s plain strip |

## 32-bit build

| Issue | What to do |
| --- | --- |
| It crashes where the original crashes, apart from the built-in community fixes | Use the 64-bit build |
| A DLL mod that is not on the [built-in list](BUILT-IN-MODS.md) does nothing, unless it uses only the game's own plugin interface, such as SC4 Time Control. The features of the mods on the list work | Keep the original game for other DLL mods |
| The original’s 32-bit memory limit applies | Use the 64-bit build for very large plugin folders |
| The hardware renderer (DirectX 7) can run poorly on some modern PCs, as the original does: on one laptop with integrated AMD graphics, at 1024x768 full screen, it was level with the original game, and the software renderer was faster when zoomed in (60 frames a second against 39 to 47). The 32-bit build is performance-optimized since 1.0.3; in our own tests its game code uses about 1.2 times the original’s processor time per frame, which has not been measured on a PC yet | Choose Renderer: Software in Graphics Options, or use the 64-bit build |
| My Sim mode: a click elsewhere does not redirect a Sim who is already on the way, and the U-Drive button does nothing unless the Sim is at home, at work or driving a car. The original game does the same | Pick up the destination pin by its head and put it down in the new place, or use the 64-bit build, which redirects on a click and greys out the button when it can't be used |
| Renaming a city by changing only its capitals (“Oak” to “OAK”) deletes the city at the next save. The original game does the same | Rename it to something different first, save, then rename it to the name you want. Or use the 64-bit build |
| A save that cannot finish (full disk, crash, power cut) can leave the city’s file missing or empty, or damage neighbouring cities. The original game saves the same way | Keep a backup of your regions, or use the 64-bit build. If `City - Name.sc4` is missing or empty and `City - Name.sc4_` lies beside it, close the game, move the empty file away and rename the other one to `.sc4` |
| A city with a damaged file can open as a new, empty city; saving it replaces the damaged file. The original game does the same | Leave without saving and restore a backup, or use the 64-bit build, which refuses the damaged city |
| The regional supply of Regional Supply and Demand 1.0 is not kept after you quit, as on the original game | Use the 64-bit build for a region that depends on it |
| Sharp menu text, autosave copies and following a trip are not in the 32-bit build. Null 45's Auto Save DLL works in it | Use the 64-bit build |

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
- Mod sets beyond those on the [tested list](MOD-COMPATIBILITY.md), and those sets on a Windows PC beyond a short try of NAM and CAM: they ran on Linux.
- Windows 7 and 8. Nothing was run there, so they are not listed as supported.
- Real trips on elevated highways and with monorail (no test city has a monorail with riders), following a traveler onto a passenger train, and buses and trains on real trips on a Windows PC.
- Bridge shadows on monorail bridges and NAM’s bridges.
