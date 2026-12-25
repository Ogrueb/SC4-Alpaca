# Reporting a problem

All reports go in this repository's [issues](https://github.com/Ogrueb/SC4-Alpaca/issues): play bugs, crashes, installer failures, and problems building from source. [Project Vicuña](https://gitlab.com/GlassBridge/project_vicuna), the source, has no issue tracker; code changes are sent there as merge requests.

Questions and ideas that are not a problem report can go in [Discussions](https://github.com/Ogrueb/SC4-Alpaca/discussions).

## Before you report

1. Read the [known issues](KNOWN-ISSUES.md).
2. Search the open issues for the same problem and add to it if you find one.
3. Try it once in the original `SimCity 4.exe`. If the original does the same, say so: the 32-bit baseline keeps the original's behaviour on purpose, and the 64-bit build may still be able to improve on it.
4. If you use mods, try once with an empty Plugins folder, or say which mods are installed.

## What to include

- **Which download**: Windows 64-bit, Windows 32-bit or Linux, and the release number.
- **Your game copy**: GOG or Steam.
- **Your PC**: Windows or Linux version, graphics card, screen resolution and display scale (100 %, 125 % and so on).
- **What you did, what you expected, what happened.** Steps that make it happen again are worth more than anything else.
- **A screenshot** for anything you can see.

And the files that fit the problem:

| Problem | Attach |
| --- | --- |
| The installer fails | `install.log` and `install.json` from the `SC4A` folder (32-bit build: `SC4A-32`) beside the installer |
| The game crashes | The newest file in `Documents\SimCity 4\Exception Reports` |
| The game will not start, or the picture is wrong (64-bit) | `scvk.log` from the game's `Apps` folder |
| A feature or mod is not doing what it should | `Documents\SimCity 4\SC4A-features.log` (32-bit build: `SC4A-32-features.log`) |
| It happens in one city | The city's `.sc4` file, zipped, if you are willing to share it |

On Linux the same files are under `Documents/SimCity 4` in your home folder; also paste what the terminal showed.

## Privacy

Issues are public. Log files and crash reports contain folder paths, which usually include your Windows user name. Open them in a text editor and blank that out first if you prefer. Never attach files from the game itself.

## What happens next

This is a small volunteer project. Reports are read, but there is no promise of a fix or a date. Crashes and lost cities come first.
