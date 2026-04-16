> This guide explains how to build projects under any version of **Serious Engine 1** on modern Windows systems.

# Table of Contents

- [Preamble](#Preamble)
- [Project setup](#Project-setup)
- [Building under 1.05, 1.07, 1.50 etc.](#Building-under-105-107-150-etc)
  - [Debugging](#Debugging)
- [Building under 1.10](#Building-under-110)
  - [Available SDK](#Available-SDK)
  - [Clean 1.10 sources](#Clean-110-sources)
  - [Forks of 1.10](#Forks-of-110)
  - [Serious Sam: Revolution](#Serious-Sam-Revolution)

# Preamble
You may have been linked to this page from various projects that are based on this SDK to some extent.

This guide focuses primarily on building Serious Sam mods under the old versions of Serious Engine 1 (mainly [TFE 1.05](https://store.steampowered.com/app/41050/Serious_Sam_Classic_The_First_Encounter/) and [TSE 1.07](https://store.steampowered.com/app/41060/Serious_Sam_Classic_The_Second_Encounter/)) but it is also useful for building mods under other optional configurations, such as [TSE 1.10](https://github.com/Croteam-official/Serious-Engine) or [Serious Sam Classics: Revolution](https://store.steampowered.com/app/227780/Serious_Sam_Classics_Revolution/).

# Project setup
Before building, make sure to update all submodules in the repository:
```
git submodule update --init --recursive
```

# Building under 1.05, 1.07, 1.50 etc.
This SDK is designed to be built under the most relevant versions of Serious Engine 1, more specifically **1.05** (TFE, TSE) and **1.07** (TSE).

In order to make the code compatible with these versions, you have to use **MSVC 6.0** compiler. Since this SDK is designed for modern IDEs, you cannot use an old compiler out of the box.

1. Install **Microsoft Visual C++ 6.0** with Service Pack 6. [See guide with details](Visual-Studio-Installation#microsoft-visual-c-60).
2. Install **Visual Studio 2010**. [See guide with details](Visual-Studio-Installation#visual-studio-2010).
3. Install [Daffodil](https://github.com/manusoft-gh/manusoft-daffodil/releases/download/R2.6.6/Daffodil.2.6.6.ENU.msi), which contains build configurations for old compilers for **Visual Studio 2010**. [Source](https://github.com/manusoft-gh/manusoft-daffodil).
4. (Optional) Install a Visual Studio of your choice (if it's newer than 2010).

> [!IMPORTANT]
> Before building, make sure that the platform toolset for the relevant projects is set to `v60` (**Project properties** -> **Configuration Properties** -> **General** -> **Platform Toolset**).

## Debugging
Visual Studio after 2010 cannot use program database files (`.pdb`) that are generated with **MSVC 6.0**, making traditional debugging impossible.

There are two ways around this:
1. Attach to the running process using **Visual Studio 2010** (recommended) or **Microsoft Visual C++ 6.0**.
2. Build under **Serious Engine 1.10** using the same IDE that was used for the engine sources and debug using it (see below).

# Building under 1.10
Any project derived from this SDK can be built under **Serious Engine 1.10**, including its forks.

## Available SDK
This SDK includes [headers and libraries](https://github.com/DreamyCecil/SE1-ModSDK/tree/includes/Engine110) of the open-source release of **Serious Engine 1**:

<details>
<summary>See contents</summary>

- Headers from the latest commit:
  - `Includes/Engine110/Engine`
- Static libraries built using **Visual Studio 2013**:
  - `Includes/Engine110/Engine.lib`
  - `Includes/Engine110/EngineD.lib`
  - `Includes/Engine110/EngineGUI.lib`
  - `Includes/Engine110/EngineGUID.lib`

</details>
  
Additionally, it includes [headers and libraries](https://github.com/DreamyCecil/SE1-ModSDK/tree/includes/EngineRev) for **Serious Sam Classics: Revolution**:

<details>
<summary>See contents</summary>

- Recreated headers based on 1.10:
  - `Includes/EngineRev/Engine`
- Static libraries based on the latest Steam build:
  - `Includes/EngineRev/Engine.lib`
  - `Includes/EngineRev/EngineGUI.lib`
  - `Includes/EngineRev/EntitiesV.lib`
  - `Includes/EngineRev/GameGUIV.lib`
  - `Includes/EngineRev/GameV.lib`

</details>

> [!TIP]
> Example build configurations for 1.10 engines that you may encounter:
> - `Debug_TSE110` - Debug build for **Serious Engine 1.10**.
> - `Release_TSE110` - Release build for **Serious Engine 1.10**.
> - `Debug_SSR110` - Debug build for **Serious Sam: Revolution**.
> - `Release_SSR110` - Release build for **Serious Sam: Revolution**.

## Clean 1.10 sources
If you wish to build this SDK under clean 1.10 sources, you must use 2013's compiler for proper linking with the included libraries.  
Otherwise you need to manually rebuild them using your preferred compiler and replace existing static libraries under `Includes/Engine110`.

## Forks of 1.10
If you wish to build this SDK under another version/fork of 1.10, follow these steps:

1. Copy all header files from `Engine` folder into `Includes/Engine110/Engine`.
2. Copy built static libraries and replace existing ones under `Includes/Engine110`.

## Serious Sam: Revolution
If you wish to build this SDK under **Revolution**, you'll have to find a way to inject new code into the game.

- The simplest way to do this is to build the "mod" part, which consists of `Entities` and `Game` projects, the libraries of which will have to replace the game's `Entities.dll` and `Game.dll` files, respectively.
- Alternatively, you can use the [Serious Engine 1 Injector](https://github.com/DreamyCecil/SE1-Injector) for making the game run your code at specific points, allowing you to hook your library to the engine and execute new code (such as register new console commands in the shell).

> [!WARNING]
> This SDK does not contain vanilla logic of **Serious Sam: Revolution** and will result in missing content (such as new weapons and gamemodes) and inability to play in multiplayer on vanilla servers or with clients running the vanilla version of the game.