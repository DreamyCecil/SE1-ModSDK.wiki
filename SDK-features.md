# Preprocessor definitions

This SDK defines special preprocessor definitions in order to determine which version of the engine and which game the project is being built for.

These macros are defined in the [property sheets](https://github.com/DreamyCecil/SE1-ModSDK/blob/includes/Properties/SeriousEngine.props) of the includes, as well as in a [separate header file](https://github.com/DreamyCecil/SE1-ModSDK/blob/includes/Properties/SeriousEngine.h), if property sheets cannot be used.

[SDK includes](https://github.com/DreamyCecil/SE1-ModSDK/tree/includes) also make use of these macros. If none of the following macros are ever defined prior to including Serious Engine headers, `Engine.h` of each version will automatically define them based on the used game SDK. For example, `Engine107/Engine/Engine.h` will include `Properties/SeriousEngine.h` and then define `SE1_GAME` as `SS_TSE` and `SE1_VER` as `SE1_107`.

## Serious Engine 1 games

`SE1_GAME` macro can be defined as one of the following values, depending on the build configuration.

These values cannot be sorted in any way. Specific characters have been picked in order to represent specific games.

For example, to check if it's any of the classic Serious Sam games, the condition can be written as:
```cpp
#if SE1_GAME == SS_TFE || SE1_GAME == SS_TSE
  // ...
#endif
```

| Macro | Value (as char/integer) | Meaning |
| --- | --- | --- |
| Croteam | | |
| `SS_TFE` | `'F'` | Serious Sam: The First Encounter |
| `SS_TSE` | `'S'` | Serious Sam: The Second Encounter |
| `SS_XBX` | `'X'` | Serious Sam Xbox |
| `SS_150` | `'B'` | b1.50 patch |
| `SS_REV` | `'R'` | Serious Sam Classics: Revolution |
| `SS_EVA` | `'A'` | Serious Sam Alpha (Evaluation Build) |
| Third party | | |
| `SE_ABZ` | `'a'` | Alpha Black Zero |
| `SE_BH3` | `'b'` | Bird Hunter 2003 |
| `SE_CCS` | `'c'` | Carnivores: Cityscape |
| `SE_DH3` | `'d'` | Deer Hunter 2003 |
| `SE_EC` | `'e'` | EuroCops |
| `SE_LC` | `'l'` | Last Chaos |
| `SE_NF` | `'n'` | Nitro Family |
| `SE_RK` | `'r'` | Rakion / Rakion: Chaos Force |

## Serious Engine 1 versions

`SE1_VER` macro can be defined as one of the following values, depending on the build configuration.

These values are relatively comparable and can be sorted in order of releases (from the oldest engine version to the newest).

For example, to check if the game runs on any engine of Serious Sam Classics, the condition can be written as:
```cpp
#if SE1_VER >= SE1_105 && SE1_VER <= SE1_110
  // ...
#endif
```

| Macro | Value (as integer) | Official version | Games |
| --- | --- | --- | --- |
| Development versions | | | |
| `SE1_EVA` | `1` | unknown | Serious Sam Alpha (Evaluation Build) |
| `SE1_PB1` | `10` | unknown | Serious Sam - Public Test 1 |
| `SE1_PB2` | `20` | unknown | Serious Sam - Public Test 2 |
| `SE1_PB21` | `21` | unknown | Serious Sam - Public Test 2.1 |
| `SE1_100` | `100` | 1.00 / 1.00a / 1.00b / 1.00c | Official & regional TFE releases |
| `SE1_102` | `102` | 1.02 | TFE demo; Carnivores: Cityscape |
| `SE1_104` | `104` | 1.04 | TFE update |
| Retail versions | | | |
| `SE1_105` | `105` | 1.05 | Steam/Gold Edition of TFE; Official TSE release; TSE demo |
| `SE1_107` | `107` | 1.07 | Steam/Gold Edition of TSE; Bird Hunter 2003; Deer Hunter 2003 |
| `SE1_110` | `110` | 1.10 | SSR; Open-source |
| `SE1_150` | `150` | 1.50 | SSX; b1.50 patch; Most third-party games |

# SDK configuration

By default, each build configuration in the solution is set up the way that will build mods specifically for The First Encounter (with "TFE" in the middle of configuration names, i.e. `Debug_TFE105` and `Release_TFE105`) or The Second Encounter (with "TSE" in the middle of configuration names, i.e. any other configuration).

You can customize this behavior and build The Second Encounter mod for The First Encounter and vice versa, if needed.

Build configurations are setting up a specific value for the `SE1_GAME` macro (`SS_TFE` and `SS_TSE` for TFE and TSE respectively). In order to force a specific game, you can override these macros in projects' preprocessor definitions.

## Specifying Serious Sam game

1. Right click on any project in the solution and click "Properties".
2. Select desired build configuration and go to "Configuration Properties" -> "C/C++" -> "Preprocessor".
3. Select "Preprocessor Definitions" property and set the cursor right after `$(SamEnginePreproc);%(PreprocessorDefinitions);`.
4. Insert `SE1_GAME=SS_TFE;` or `SE1_GAME=SS_TSE` depending on which game logic you want to use. It's ***what your mod is*** and ***not the game*** you want to build your mod for!
4. Click "Apply" or "OK" and close the properties.

This, however, is not it. For example, if you decide to base your mod on the `EntitiesTSE` project to utilize its entities and logic but build under The First Encounter, the module will simply not build.

## Building specific Entities project

Let's say that you want to make `EntitiesTSE` project build instead of `EntitiesTFE` while building under The First Encounter. To do that, follow these steps:
1. Navigate the top menu and go to "Build" -> "Configuration Manager...".
2. Select "Active solution configuration" of your choice (`Debug_TFE105` or `Release_TFE105`).
3. Disable "Build" checkbox for the `EntitiesTFE` project and enable it for `EntitiesTSE` instead.
4. Close the window.

These steps work for any kind of configuration. You can even include your own "Entities" project in the solution and build that instead of either one from the SDK itself!