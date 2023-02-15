# Notes about the SDK

## Preprocessor definitions

This SDK defines special preprocessor definitions in order to determine which version of the engine and which game the project is being built for.

These macros are defined in the [property sheets](https://github.com/DreamyCecil/SE1-ModSDK/blob/includes/Properties/SeriousEngine.props) of the includes, as well as in a [separate header file](https://github.com/DreamyCecil/SE1-ModSDK/blob/includes/Properties/SeriousEngine.h), if property sheets cannot be used. [SDK includes](https://github.com/DreamyCecil/SE1-ModSDK/tree/includes) also make use of these macros.

### Serious Engine 1 games

`SE1_GAME` macro can defined as one of the following values, depending on the build configuration.

These values cannot be sorted in any way. Specific characters were picked to be able to represent a specific game.

For example, to check if it's any of the classic Serious Sam games, the condition can be written as:
```
SE1_GAME == SS_TFE || SE1_GAME == SS_TSE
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

### Serious Engine 1 versions

`SE1_VER` macro can defined as one of the following values, depending on the build configuration.

These values are relatively comparable and can be sorted in order of releases (from the oldest engine version to the newest).

For example, to check if the game runs on any engine of Serious Sam Classics, the condition can be written as:
```
SE1_VER >= SE1_105 && SE1_VER <= SE1_110
```

| Macro | Value (as integer) | Official version | Games |
| --- | --- | --- | --- |
| Development versions | | | |
| `SE1_EVA` | `1` | unknown | Serious Sam Alpha (Evaluation Build) |
| `SE1_PB1` | `10` | unknown | Serious Sam - Public Test 1 |
| `SE1_PB2` | `20` | unknown | Serious Sam - Public Test 2 |
| `SE1_PB21` | `21` | unknown | Serious Sam - Public Test 2.1 |
| `SE1_100` | `100` | 1.00 / 1.00a / 1.00c | Official TFE release; TFE updates |
| `SE1_101` | `101` | 1.01 | Regional TFE release |
| `SE1_102` | `102` | 1.02 | TFE demo; Carnivores: Cityscape |
| `SE1_104` | `104` | 1.04 | TFE update |
| Retail versions | | | |
| `SE1_105` | `105` | 1.05 | Steam/Gold Edition of TFE; Official TSE release; TSE demo |
| `SE1_107` | `107` | 1.07 | Steam/Gold Edition of TSE; Bird Hunter 2003; Deer Hunter 2003 |
| `SE1_110` | `110` | 1.10 | SSR; Open-source |
| `SE1_150` | `150` | 1.50 | SSX; b1.50 patch; Most third-party games |

## SDK configuration

By default, each build configuration in the solution is set up the way that will build mods specifically for The First Encounter (with "TFE" in the middle of configuration names, i.e. `Debug_TFE105` and `Release_TFE105`) or The Second Encounter (with "TSE" in the middle of configuration names, i.e. any other configuration).

You can customize this behavior and build The Second Encounter mod for The First Encounter and vice versa, if needed.

Build configurations are setting up a specific value for the `SE1_GAME` macro (`SS_TFE` and `SS_TSE` for TFE and TSE respectively). In order to force a specific game, you can override these macros in projects' preprocessor definitions.

1. Right click on any project in the solution and click "Properties".
2. Select desired build configuration and go to "Configuration Properties" -> "C/C++" -> "Preprocessor".
3. Select "Preprocessor Definitions" property and set the cursor right after `$(SamEnginePreproc);%(PreprocessorDefinitions);`.
4. Insert `SE1_GAME=SS_TFE;` or `SE1_GAME=SS_TSE` depending on which game logic you want to use. It's **what you mod is** and **not the game** you want to build your mod for!
4. Click "Apply" or "OK" and close the properties.

This is, however, is not it. For example, if you decide to base your mod on the `EntitiesTSE` project to utilize its entities and logic but build under The First Encounter, the module will simply not build.

To make it build instead of `EntitiesTFE`, follow these steps:
1. Navigate the top menu and go to "Build" -> "Configuration Manager...".
2. Select "Active solution configuration" of your choice (`Debug_TFE105` or `Release_TFE105`).
3. Disable "Build" checkbox for the `EntitiesTFE` project and enable it for `EntitiesTSE` instead.
4. Close the window.

These steps work for any kind of configuration. You can even include your own "Entities" project in the solution and build that instead of either one from the SDK itself!

# Visual Studio installation

This is a guide on what to install for older Visual Studio versions.

If you just want to make mods for Serious Sam using MSVC 6.0, you don't need to install many components for each studio.

## Microsoft Visual C++ 6.0

**Important!** If you're installing MSVC++ 6.0 on Windows 8 or newer, make sure to turn **OFF** the `Data Environment` option despite the warning that may pop up, otherwise the installation will not complete!

1. In the main options window leave `Microsoft Visual C++ 6.0` **ON** and turn everything else **OFF**.
2. Go under the C++ option ("Change Option..." button) and leave everything **ON**.
3. Go under `VC++ MFC and Template Libraries` and then `MS Foundation Class Libraries` and turn these **ON**:
- [x] **Static Libraries for Unicode**
- [x] **Shared Libraries for Unicode**
4. Return back, go under `VC++ Runtime Libraries` and turn this **OFF**:
- [ ] **CRT Source Code**
5. Return back, go under `VC++ MFC and Template Libraries` and then `MS Foundation Class Libraries` and turn this **OFF**:
- [ ] **Browser Database**
6. Register environment variables in the next window and proceed.
7. If you get prompted to "overwrite JIT Settings", click "No".
8. After the installation is complete, install **Service Pack 6**.

## Visual Studio 2010

1. Select "Custom" installation.
2. In the next window leave `Visual C++` **ON** (with `X64 Compilers and Tools`).
3. Turn everything else **OFF**.

If you want some variety, install `Visual C#` for Windows Forms and such. But if you're using newer studios, better stick to their features.