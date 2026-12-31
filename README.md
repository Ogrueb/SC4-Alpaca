# Alpaca

Alpaca is a free and open port of SimCity 4 Deluxe, rebuilt from scratch for stability, compatibility and quality of life.

**Alpaca contains none of the original game's code or data.** You need your own copy of SimCity 4 Deluxe 1.1.641 from GOG or Steam. The installer builds the program on your PC from that copy and puts it beside the original, which stays untouched. Your cities, regions and plugins work in both.

## Download

Get the newest release from the [Releases page](https://github.com/Ogrueb/SC4-Alpaca/releases).

| Download | For | What it is |
| --- | --- | --- |
| Windows, 64-bit (modern) | Most players | Any resolution and UI scale, crash guards, safer saves, built-in mod support with its own Mods window, no memory patch needed, new features |
| Windows, 32-bit (baseline) | Comparing with the original, DLL mods that use only the game's own plugin interface, PCs without Vulkan | Behaves like the original 1.1.641, bugs included; DirectX 7 and software rendering |
| Linux, 64-bit (beta) | Linux players | The modern build as a native program, no Wine. Beta: little tested on real PCs so far |

The two Windows builds can be installed side by side. They share your cities and plugins, and each keeps its own settings.

The installers are not signed. Windows shows "Windows protected your PC": choose **More info**, then **Run anyway**. Each release lists the SHA-256 of its files so you can check your download first.

## Why the 64-bit build

- **Modern display and interface.** Any resolution, widescreen, borderless full screen, a UI scale up to 200 % with sharp menu text, and the city drawn at your screen's true resolution, at your display's refresh rate when your PC keeps up.
- **Stability.** The original's known crashes are guarded in the program itself, and `-CPUCount:1` is not needed.
- **Crash and save handling.** A crash writes an emergency copy of your city first. A save that cannot finish leaves you the city you had, and a damaged city is refused instead of opening empty. An optional autosave keeps separate copies of the city you are playing.
- **Mod support in the program.** The features of 41 common DLL mods, NAM among them, are [built in](BUILT-IN-MODS.md), each at a version that Alpaca maintains. The Mods window in the game lists them all: choose Off, Built-in or External for each mod and change its settings there. Popular mod sets, the full NAM and CAM among them, have been [tested](MOD-COMPATIBILITY.md). The 32-bit build has the same list and window.
- **No memory patch needed.** The original as sold can use 2 GB of memory, and 4 GB with the 4 GB patch. The 64-bit build has neither limit.

**What you give up.** A DLL mod whose features are not [built in](BUILT-IN-MODS.md) does nothing in the 64-bit build, and a few built-in ones lack a part of the original mod; the list says which. The 64-bit build also needs a graphics driver with Vulkan, uses more memory than the original for the same city, and is young: see the [known issues](KNOWN-ISSUES.md). Back up your regions before the first run.

## What you need

- SimCity 4 Deluxe 1.1.641 from GOG or Steam, installed. Disc copies and other versions are not supported yet.
- Windows 10 or 11 (64-bit), or a 64-bit Linux from 2022 or newer.
- For the 64-bit builds, a graphics driver with Vulkan.

## Install and play

1. Unpack the download into a folder of its own.
2. Windows: double-click `install.cmd`. Linux: run `./install.sh`.
3. Start `SC4A.exe` (32-bit build: `SC4A-32.exe`, Linux: `SC4A`) from the game's `Apps` folder.

`README.txt` inside each download has the full steps, the settings file and what to do when something goes wrong.

## What is different from the original

- **Your DLL mods' features work.** Alpaca has the features of 41 common DLL mods, NAM among them, [built in](BUILT-IN-MODS.md), in both builds. Keep your Plugins folder as it is: when Alpaca finds NAM.dll, Submenus, More Building Styles or another DLL on the list anywhere in Plugins, it switches its own copy of that feature on and follows the DLL's ini file. The community fixes (SC4Fix, DBPF Loading and others) are always on and need no DLL.
- **A Mods window.** The Mods button in the game opens a list of every built-in mod with its version and three buttons: Off, Built-in and External. When a mod's DLL is in Plugins, its built-in copy is on by default; the buttons switch any mod on or off by hand. Some mods need their own data files in Plugins. Each mod's own settings are below its entry, and a second tab holds Alpaca's options. Your choice comes before what is in Plugins and applies from the next start.
- **Plugin files work as before.** `.dat`, `.SC4Lot`, `.SC4Model` and `.SC4Desc` files load as in the original, and so does a Plugins folder set up by sc4pac.
- **Extras.** Cars, trucks, buses, trains and walkers making real trips that the camera can follow from door to door, an autosave with separate copies, realistic bridge and power line shadows, longer holiday effects, optional longer-lasting traffic, no frame-rate cap, faster loading and saving. Most are in the 64-bit build only.
- **Other DLL mods, and new ones.** Alpaca does not run the DLL files themselves, because they patch the original program. A DLL mod that is not on the built-in list therefore does nothing, with one exception: the 32-bit build loads DLL mods that use only the game's own plugin interface, such as SC4 Time Control. Keep the original game for the rest, or [ask for one to be built in](https://github.com/Ogrueb/SC4-Alpaca/issues/new/choose). New mods can use Alpaca's experimental [extension interface](EXTENSION-INTERFACE.md), which both builds load.
- **Old online code off.** The game's 2003 network code is switched off.
- **A faithful mode.** One switch makes everything behave as the original would with your installed DLLs.

The extras, the fixes and the mod features are optional: each has a switch in the game's Mods window and in the settings file, listed in `README.txt`. The [release notes](https://github.com/Ogrueb/SC4-Alpaca/releases/latest) have the full list.

## Help and bug reports

- [Known issues](KNOWN-ISSUES.md)
- [How to report a problem](SUPPORT.md), then [open an issue](https://github.com/Ogrueb/SC4-Alpaca/issues/new/choose)
- [Built-in mods](BUILT-IN-MODS.md): every DLL mod whose features are part of Alpaca
- [Tested mod sets](MOD-COMPATIBILITY.md): what was run on the 64-bit build, and the result
- [Extension interface](EXTENSION-INTERFACE.md): for mod authors, how a DLL mod can work with Alpaca
- [Roadmap](ROADMAP.md): what is planned after 1.0

## Source code

Alpaca is built from the source of **Project Vicuña**, which is free software under GPL-3.0-or-later. Each release names the Vicuña version it was built from (Alpaca 1.0.6 is built from Project Vicuña 1.0.6). To read, build or change the code, go to [Project Vicuña](https://gitlab.com/GlassBridge/project_vicuna). This repository holds only the releases, the player documents and the issue tracker, which also takes reports about building from source.

The downloads bundle third-party tools and libraries (LLVM's linker, Python, SDL 3, scvk); their licences are inside each download.

## Acknowledgements

- **The plugin authors** whose work is built into Alpaca: nsgomez (SC4Fix, Extra Cheats), Null 45 (0xC0000054), memo33, caspervg, Spamoidutout, bhmantan, the NAM Team and the CAM Team. See [Built-in mods](BUILT-IN-MODS.md) for what each one gave.
- **[SimCity4-Decomp](https://github.com/ploppable-llama/SimCity4-Decomp)**, which rebuilds the same Windows program byte for byte. Its matched functions were read side by side with Project Vicuña's to find where ours behaved differently from the original. Each difference was then confirmed in the original's machine code and corrected from that. More than eighty faults were found and fixed this way. None of its code is in Alpaca. Its finding that the GOG and Steam copies hold the same program led to our own tool that accepts either copy.
- **Avenue**, a Rust port of the game under GPL-3.0, since taken offline. Its notes on faults in the original game led to seven of Alpaca's crash and data-loss guards and to the eleven optional fixes behind the `GameplayFixes` switch. Its test scenarios, run on the original game and on ours, led to four fixes of faults in our own code. None of its code is in Alpaca.
- **The Simtropolis members** who shared their cities and regions, which gave great test cases for bugs and performance testing.
- **The SimCity 4 community**, which has kept this game alive, documented and worth playing for more than twenty years.
- **Anthropic**, for the extra tokens that brought the work to completion by the end of 2026.

## Not affiliated

SimCity is a trademark of Electronic Arts. Alpaca and Project Vicuña are not made, endorsed or supported by Electronic Arts or Maxis.
