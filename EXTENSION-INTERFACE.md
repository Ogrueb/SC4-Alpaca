# The extension interface

This page is for mod authors. It describes how a DLL mod can work with Alpaca, in the 64-bit build as well as the 32-bit one.

**Status: experimental, version 0.1.** Nothing in it is frozen yet. Read "What is experimental" before you build on it.

## Why a new interface

DLL mods for the original SimCity 4 patch the program at fixed addresses. That cannot work on a rebuilt program, whose code is elsewhere, and it cannot work at all in a 64-bit program. Alpaca therefore has the common DLL mods [built in](BUILT-IN-MODS.md), and offers this interface for everything else: a versioned, flat C interface through which a plugin

- registers callbacks at named places in the game ("hooks"),
- calls a table of host functions, and
- reaches game objects through opaque handles, never through the game's own classes or memory.

One source builds for both of Alpaca's Windows builds.

## Where the files are

The interface is part of the source, [Project Vicuña](https://gitlab.com/GlassBridge/project_vicuna), in the `abi/` folder:

| File | What it is |
| --- | --- |
| [`abi/include/sc4d/sc4d_abi.h`](https://gitlab.com/GlassBridge/project_vicuna/-/blob/main/abi/include/sc4d/sc4d_abi.h) | The C header. It is the contract: version, hooks, payloads, the host's function table, the entry points. Every hook and function is documented in its comments (MIT) |
| [`abi/include/sc4d/sc4d_abi.hpp`](https://gitlab.com/GlassBridge/project_vicuna/-/blob/main/abi/include/sc4d/sc4d_abi.hpp) | A thin header-only C++ layer over the C header. A convenience, with no binary promise of its own (MIT) |
| [`abi/samples/style_filter/`](https://gitlab.com/GlassBridge/project_vicuna/-/tree/main/abi/samples/style_filter) | A sample plugin in plain C (MIT) |
| [`abi/host/`](https://gitlab.com/GlassBridge/project_vicuna/-/tree/main/abi/host) | The host side: registration and dispatch (GPL-3.0-or-later, part of the program) |

The headers and the sample are MIT licensed so that a plugin may carry any licence. You need only the two headers to build a plugin.

## A plugin in outline

A plugin is a DLL that exports two functions, and optionally a third:

```c
#include "sc4d/sc4d_abi.h"

static const sc4d_plugin_info k_info = {
    sizeof(sc4d_plugin_info), SC4D_ABI_VERSION, /* plugin_version */ 1,
    /* flags */ 0, /* id: a random 32-bit number */ 0x5A17C0DEu, 0,
    "My plugin", "My name"
};

SC4D_PLUGIN_EXPORT const sc4d_plugin_info *SC4D_CALL sc4d_plugin_query(void) {
    return &k_info;                 /* must have no side effects */
}

SC4D_PLUGIN_EXPORT sc4d_status SC4D_CALL sc4d_plugin_start(const sc4d_host *host,
                                                          sc4d_plugin *self) {
    /* register hooks, settings, cheats and message handlers here */
    return SC4D_OK;                 /* anything else disables the plugin */
}

/* optional: SC4D_PLUGIN_EXPORT void SC4D_CALL sc4d_plugin_stop(void) */
```

The sample plugin shows the rest in about 120 lines: a hook that widens which buildings may grow, a hook that adds a line to the query tool's tip, a setting, a cheat, a Lua function, and reading a building's properties through a handle.

## Build

- Compile the plugin as an ordinary Windows DLL with `abi/include` on the include path. Any C or C++ compiler will do; the sample needs no C library.
- A plugin links against nothing of the game. Everything it calls arrives in the host table passed to `sc4d_plugin_start`.
- Build it twice if you want both builds: a 64-bit DLL for the 64-bit build (`SC4A.exe`) and a 32-bit DLL for the 32-bit build (`SC4A-32.exe`). The source is the same. Every structure in the header has the same layout at 32 and 64 bits.
- The calling convention is `__cdecl` on 32-bit Windows and the platform's only convention at 64 bits. `SC4D_CALL` takes care of it.

## Install and load

- Put the DLL in the top level of a Plugins folder (the game's or the one in `Documents\SimCity 4`), like a DLL mod for the original. Plugins in subfolders are not loaded.
- Alpaca reads the DLL file's export names before it loads anything. A DLL that exports `sc4d_plugin_query` is treated as a plugin for this interface.
- It then loads the plugin, calls `sc4d_plugin_query`, checks the version (see "Versions") and calls `sc4d_plugin_start` once, after the game's framework is up and before the `APP_POST_INIT` hook.
- `<name>.ini` beside the DLL with `[Admin] Enabled=false` disables a plugin, the same rule DLL mods use today.
- Plugins load in path order. At most 64 plugins are loaded.
- A plugin's DLL is never unloaded while the game runs. `sc4d_plugin_stop`, if exported, runs at shutdown.
- **Faithful mode starts no plugin.** With `Faithful=1` or `-Faithful` the plugins are listed as "not started: faithful mode", because the original game has no such interface.

What happened to each plugin is written to `SC4A-plugins.log` in the Plugins folder under `Documents\SimCity 4` (32-bit build: `SC4A-32-plugins.log`): accepted, refused for its version, disabled by its ini, or failed to start. The file is only written when at least one plugin was found.

Plugins have been run in the Windows builds. They have not been tried in the Linux beta.

## Hooks

A plugin registers a callback with `host->hook_add(self, hook, priority, fn, user, &reg)`. There are three kinds of hook:

| Kind | Callbacks that run | What the game does |
| --- | --- | --- |
| NOTIFY | All, in order; the return value is ignored | Continues |
| FILTER | All, in order; each sees the previous one's changes | Uses the final values |
| DECIDE | In order, until one returns `SC4D_HANDLED` | Uses that callback's result; if none answers, runs its own code unchanged |

The order is ascending priority (default 0, negative runs earlier), then plugin load order, then registration order. Two plugins that hook the same place run one after the other in a defined order; they do not have to agree on patched bytes as two DLL mods do today.

With no callback registered, the hooked code runs exactly as without the interface.

Version 0.1 has 34 hooks:

| Area | Hooks |
| --- | --- |
| Lifecycle | `APP_POST_INIT`, `APP_PRE_SHUTDOWN`, `CITY_POST_INIT`, `CITY_PRE_SHUTDOWN`, `CITY_POST_LOAD`, `CITY_PRE_SAVE`, `SIM_TICK` |
| Resources | `PLUGINS_SCANNED`, `RESOURCE_LOADED`, `EXEMPLAR_LOADED` |
| Build menus | `CATALOG_ITEM`, `MENU_BUTTON` |
| Growth | `GROWTH_BUILDING_COMPATIBLE`, `GROWTH_LOT_CONFIG_SUITABLE`, `GROWTH_CANDIDATE_SCORE`, `GROWTH_STYLES` |
| Networks and traffic | `NETWORK_DRAW`, `NETWORK_AUTOCOMPLETE`, `ZONE_PAINT`, `PATH_RESULT`, `TRAFFIC_NETWORK_CHANGED` |
| Tools | `LOT_PLACE`, `TOOL_INPUT`, `DEMOLISH` |
| Query tool and text | `QUERY_DIALOG`, `QUERY_HOVER_TEXT`, `TEXT_TOKEN` |
| Data views | `DATA_VIEW_HIGHLIGHT` |
| View and terrain | `RENDER_PASS`, `REGION_THUMBNAIL`, `CAMERA_BOUNDS`, `TERRAIN_CHANGED`, `COVERAGE_RECALC` |
| Lua | `LUA_INIT` |

In the header each name carries the prefix `SC4D_HOOK_`. The comment on each hook there says when it fires and what its payload means. Some payload fields are not filled in yet, or are told to the plugin but not taken back from it; the header says which. `host->hook_supported(id)` answers whether a host has a hook.

## Host functions

The host table has 36 functions in version 0.1:

| Group | Functions |
| --- | --- |
| Core | `log`, `build_info`, `hash_name` |
| Hooks | `hook_add`, `hook_remove`, `hook_supported` |
| Messages and cheats | `message_subscribe`, `message_post`, `cheat_add` |
| Settings | `setting_add`, `setting_get` |
| Exemplar properties | `prop_get_u32`, `prop_get_f32`, `prop_get_text`, `prop_set_u32`, `prop_set_f32`, `prop_remove` |
| Buildings and the city | `occupant_exemplar`, `occupant_bounds`, `lot_config_exemplar`, `terrain_altitude`, `network_cell_info` |
| Text and windows | `text_append`, `text_clear`, `ui_notify`, `ui_confirm`, `data_view_add` |
| Lua | `lua_add_function`, `lua_arg_count`, `lua_arg_number`, `lua_arg_text`, `lua_push_number`, `lua_push_text`, `lua_push_bool` |
| Escape hatches | `gzcom`, `draw_native` |

A few points worth knowing before you start:

- **Handles, not pointers.** Buildings, exemplars, lot configurations and texts are handles. A handle whose object is gone answers `SC4D_E_STALE_HANDLE` where a pointer would read freed memory. A payload and everything it names live for the duration of the callback; do not keep a handle past it.
- **Properties.** The `prop_get_*` functions read an exemplar's properties, merged with its parent cohort's. The `prop_set_*` functions work only on an exemplar handed to an `EXEMPLAR_LOADED` callback, during that call.
- **Settings.** A setting added with `setting_add` is shown to the player in a Mod Options window (cheat `ModSettings`, or the Mods button in the city's options bar), stored per plugin in `SC4A-plugins.ini` in the Plugins folder (32-bit build: `SC4A-32-plugins.ini`), and the plugin is called back when it changes. The player can also type the cheat `ModOption <plugin> <key> <value>`.
- **Cheats and messages.** `cheat_add` adds a one-word cheat; the callback gets the rest of the typed line. `message_subscribe` and `message_post` reach the game's message server without GZCOM interfaces.
- **Lua.** `lua_add_function` adds a function to the game's sandboxed Lua, only during `LUA_INIT`, which fires for every interpreter the game opens. Arguments and results go through the host, so a plugin never links Lua. At most 64 plugin functions.
- **Notices.** `ui_notify` and `ui_confirm` queue a message box; the game shows it between two frames, never inside a hook.
- **Strings** are UTF-8 with an explicit length. The host copies what it keeps.
- **Threads.** Everything runs on the game's main thread. Only `log` may be called from any thread.
- **Errors.** Functions return `SC4D_OK` or a negative `SC4D_E_*` code: invalid argument, stale handle, not found, wrong phase, unsupported, buffer too small, read only.

The two escape hatches are not portable. `gzcom()` returns the game's GZCOM object in the 32-bit build only, for interfaces this page does not cover; it answers `SC4D_E_UNSUPPORTED` in the 64-bit build. `draw_native()` returns the native draw object of a render pass. A plugin that uses either is tied to one build.

## Versions

The interface has its own version, `MAJOR.MINOR`, separate from Alpaca's, in `SC4D_ABI_VERSION`. It is 0.1 in Alpaca 1.0.

**Now, while it is 0.x:** no promise between versions. Any 0.x may change any hook, payload or host function. Alpaca loads only plugins built for its own exact 0.x version, and refuses any other by name in the plugin log. Expect to rebuild a plugin for each Alpaca release until 1.0 of the interface.

**From 1.0 of the interface on**, the plan is:

- A host with version `M.m` loads a plugin built for `M.n` when `n` is not greater than `m`. It refuses another major version or a newer minor version, and says so in the log. Nothing loads silently in a degraded state.
- A minor version may only append: new hooks, new host functions at the end of the table, new fields at the end of a payload, new values in an open set. A plugin checks for additions with `SC4D_HOST_HAS(host, member)`, `SC4D_HAS_FIELD(payload, type, field)` and `hook_supported`.
- Only a major version may remove or renumber a hook, change its kind, change a payload's existing fields, a function's parameters or return codes, the dispatch order, the calling convention, the thread a hook runs on, or when a hook fires in a way a plugin can observe.
- A hook or function to be removed is marked deprecated in the header at least one minor release earlier, and the host logs a warning for each plugin that uses it.

What the interface does not freeze, at any version: the game's own decisions (a bug fix may change the result a DECIDE hook is shown), the two escape hatches, and timing.

## What is experimental

- The whole interface is version 0.1 and may change with any release.
- No existing DLL mod has been rebuilt on it and released yet. The checks so far are the project's own test plugins and the sample.
- Some payload fields are placeholders and some answers are not acted on yet. The header's comments are the reference.
- There is no portable drawing API yet; `draw_native` is a stopgap.
- A plugin cannot store its own data in a city save yet.
- What happens when a save made with a plugin that changes the simulation is loaded without it is not decided. Such a plugin should set the flag `SC4D_PLUGIN_AFFECTS_SIMULATION`.

## The original's plugin system

The 32-bit build still loads DLLs through the game's own plugin system (GZCOM): a DLL that only uses its interfaces loads as before. A DLL that patches the original exe by address finds that its version check fails and leaves its patches out. The 64-bit build loads none of the existing DLL mods.

A 32-bit DLL may export both `sc4d_plugin_query` and its GZCOM entry point and set the flag `SC4D_PLUGIN_ALSO_GZCOM`; the 32-bit build then runs both, so a mod can move to hooks one step at a time.

## Feedback

This interface is meant to be shaped by the people who write mods. Which hook is missing, which payload is too thin, what your mod would need: please say so on this repository's [issue tracker](https://github.com/Ogrueb/SC4-Alpaca/issues) or in its Discussions.
