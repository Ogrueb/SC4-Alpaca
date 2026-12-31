# Roadmap

Alpaca 1.0 is the first release: a faithful 32-bit baseline, a 64-bit modern build for Windows, and a native Linux beta. This page lists what is planned after it. Nothing here has a date. Items move up when players ask for them in the [issues](https://github.com/Ogrueb/SC4-Alpaca/issues).

## Next

- **Linux out of beta.** Test the native Linux build on real PCs and graphics cards, fix what turns up, and drop the beta label.
- **Speed.** Group the renderer's draw calls so less of each frame goes to handing work to the graphics card. Then load and save times, 4K displays and late-game cities.
- **Sharper window art.** Since 1.0.6 menu text is drawn sharp at UI scales above 100 %. Icons and window frames are still enlarged, through a sharpening filter. Draw them at full size as well.

## Compatibility

- **More releases of the game.** 1.0 accepts SimCity 4 Deluxe 1.1.641 from GOG and Steam. Other releases of 1.1.641 can be added when someone provides the program file to check.
- **Extension interface, version 1.** 1.0 ships a preview of a stable interface that lets mods add features without patching the program by address. Next: review it with mod authors, then freeze version 1.
- **More hardening against broken files.** Malformed-input testing covers plugin, model and image files and, since 1.0.5, the city data inside saves. Extend it to text exemplars, UI scripts and Lua.

## Under the hood

These change nothing a player sees at first, but make the project easier to maintain and port. They are done in [Project Vicuña](https://gitlab.com/GlassBridge/project_vicuna), the source.

- **Game data in source.** Move the rest of the program's built-in tables from the player's copy of the game into the source. Your own copy of the game stays required either way.
- **Modern C++ containers.** Move the game's containers from the 2003 library it shipped with to a current standard library.
- **Software renderer from source.** The 32-bit baseline reuses the original's software renderer from your copy of the game. Rewriting it in source is optional.

## Maybe later

- **City tiles larger than large.**
- **Linux's default C++ object layout**, needed only to build with GCC or to link C++ libraries built for Linux.
- **Ready-built programs** that need no installer step. Low priority: you would still need your own copy of the game for its data files.

## Already done since this list began

First planned for after 1.0, now in it: the city at true resolution, native Linux, cars making real trips, longer-lasting traffic, lifted frame-rate caps, faster loading and saving, software rendering in the 32-bit build, sharp menu text above 100 % UI scale, an autosave, and following a trip from door to door.
