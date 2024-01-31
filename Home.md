This wiki explains how this mod SDK works and what you can do with it.

### Available pages
- [SDK features](https://github.com/DreamyCecil/SE1-ModSDK/wiki/SDK-features)

# Visual Studio installation

This is a guide on what to install for older Visual Studio versions.

If you just want to make mods for Serious Sam using MSVC 6.0, you don't need to install many components for each studio.

## Microsoft Visual C++ 6.0

*These instructions are specifically for Professional Edition! Standard and Enterprise versions have not been tested.*

*For Windows 8 and newer: You may pick any options of your choice but make sure to turn **OFF** the `Data Environment` option despite the warning that may pop up, otherwise the installation will not complete!*

1. In the main options window leave `Microsoft Visual C++ 6.0` **ON** and turn everything else **OFF**.
2. Go under the C++ option ("Change Option..." button) and leave everything **ON**.
3. Go under `VC++ MFC and Template Libraries` and then `MS Foundation Class Libraries` and turn these **ON**:
- [x] **Static Libraries for Unicode**
- [x] **Shared Libraries for Unicode**
4. In the same place turn this **OFF**:
- [ ] **Browser Database**
5. Return back twice, go under `VC++ Runtime Libraries` and turn this **OFF**:
- [ ] **CRT Source Code**
6. Register environment variables in the next window and proceed.
7. If you get prompted to "overwrite JIT Settings", click "No".
8. After the installation is complete, install **Service Pack 6**.

## Visual Studio 2010

1. Select "Custom" installation.
2. In the next window leave `Visual C++` **ON** (with `X64 Compilers and Tools`).
3. Turn everything else **OFF**.

If you want some variety, install `Visual C#` for Windows Forms and such. But if you're using newer studios, better stick to their features.