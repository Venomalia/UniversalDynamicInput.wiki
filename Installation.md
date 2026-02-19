### Contents
- [Desktop](#desktop)
- [Xbox](#xbox)
- [Android](#android)
- [RetroDECK](#retrodeck)
- [Flatpak](#flatpak)

## Desktop
[Dolphin](https://dolphin-emu.org/) for desktop Windows, MacOS and Linux based systems.

### Requires
- At least Dolphin 5.0-12801 recommended **5.0-15214** or [newer](https://dolphin-emu.org/download/), PrimeHack also has support since 1.0.5.
  > For Linux, you have to [compile Dolphin yourself](https://github.com/dolphin-emu/dolphin/wiki/Building-for-Linux) or use a [package](https://wiki.dolphin-emu.org/index.php?title=Installing_Dolphin#Linux). For Linux specifically, with Dolphin 2412 and above, an official Flatpak is available. For more information, see [https://dolphin-emu.org/blog/2024/12/02/dolphin-progress-report-release-2412/#2409-260-add-manifest-for-building-as-a-flatpak-by-cpba](https://dolphin-emu.org/blog/2024/12/02/dolphin-progress-report-release-2412/#2409-260-add-manifest-for-building-as-a-flatpak-by-cpba).

### Installation:
1. Place the **DynamicInputTextures** folder into Dolphin's **Load** directory:
    - You can find the load folder if you navigate in dolphin to `File` > `Open User Folder` and navigate to the `Load` folder.
    - By default you can also find the load folder under
        - **Windows:** _`%UserName%\Documents\Dolphin Emulator\Load`_
        - **Linux:**
            - AppImage or distro package: 
                - _`~/.dolphin-emu/Load`_ or _`~/.local/share/dolphin-emu/Load`_ depending on your system
            - Dolphin Flatpak:
                - `~/.var/app/org.DolphinEmu.dolphin-emu/data/dolphin-emu/Load`
            - PrimeHack Flatpak:
                - `~/.var/app/io.github.shiiion.primehack/data/dolphin-emu/Load`
        - **MacOS:** _`~/Library/Application Support/Dolphin/Load`_
    - The path should now look like this `.\Load\DynamicInputTextures`
2. Open Dolphin, enter `Graphics` > `Advanced` tab > Check **`Load Custom Textures`**.
3. The Internal Resolution should be 2 or **more**, enter `Graphics` > `Enhancements` tab > increase **`Internal Resolution`** above 1x.
4. As soon as you start a [supported game](../wiki/Supported-Games), Dolphin will generate and load the new button textures.  
    > If you have any problems take a look at our [troubleshooting](../wiki/Problem-solving#troubleshooting) guide.

### Clone 
It is also possible to [clone](https://git-scm.com/docs/git-clone) this repository to `Load/DynamicInputTextures`

## Xbox
[Dolphin UWP](https://github.com/UWP-Team/dolphinUWP) for Xbox Series X and S.

### Installation:
1. Place the **DynamicInputTextures** folder into Dolphin's **Load** directory,
    - You can find the load folder on your Xbox Usb drive at `Dolphin\Load`
    - The path should now look like this `Dolphin\Load\DynamicInputTextures`
2. Open Dolphin, Press Start to open the settings > `Advanced` > Check `Load Custom Textures`.
3. The Internal Resolution should be 2 or **more**, `Graphics` > increase **`Internal Resolution`** above 1x.
4. As soon as you start a [supported game](../wiki/Supported-Games), Dolphin will generate and load the new button textures.  
    > If you have any problems take a look at our [troubleshooting](../wiki/Problem-solving#troubleshooting) guide.

## RetroDECK
[RetroDECK](https://retrodeck.net/) for Linux and SteamOS. 

### Requires
- At least Retrodeck [v0.7.0b](https://www.reddit.com/r/RetroDeck/comments/149emqm/retrodeck_amazing_aozora_v070b_released/)

### Installation
Since v0.7.0b RetroDECK has an option to automatically install Universial Dynamic Input Textures for Dolphin.

## Flatpak

This section also applies to the Dolphin version installed by [EmuDeck](https://www.emudeck.com/) for SteamOS. 

### Installation

1. Place the `DynamicInputTextures` folder into Dolphin's `Load` directory,
    - To find the load folder, open Dolphin, click `File` > `Open User Folder` and navigate to the `Load` folder.
    - The path will be `$HOME/.var/app/org.DolphinEmu.dolphin-emu/data/dolphin-emu/Load`
    - If the `Load` folder does not exist, create a `Load` folder in the `$HOME/.var/app/org.DolphinEmu.dolphin-emu/data/dolphin-emu` folder.
2. Open Dolphin, click `Graphics` > `Advanced` tab > Check **`Load Custom Textures`**.
3. The Internal Resolution should be 2 or **more**. To adjust this setting, click `Graphics` > `Enhancements` tab > increase **`Internal Resolution`** above 1x.
4. As soon as you start a [supported game](../wiki/Supported-Games), Dolphin will generate and load the new button textures.  
    - If you have any problems take a look at our [troubleshooting](../wiki/Problem-solving#troubleshooting) guide.

## Android:
[Dolphin](https://play.google.com/store/apps/details?id=org.dolphinemu.dolphinemu&hl=en-US) for Android.

Installation:

1. Place the DynamicInputTextures folder into Dolphin's Load directory,
    - You can find the load folder on your device storage at `Android/Data/org.dolphinemu.dolphinemu/Files/Load`
    - The path should now look like this `Android/Data/org.dolphinemu.dolphinemu/Files/Load\DynamicInputTextures`
2. Open Dolphin, Press Start to open the settings > Advanced > Check Load Custom Textures.
3. The Internal Resolution should be 2 or more, Graphics > increase Internal Resolution above 1x.
4. As soon as you start a [supported game](https://github.com/Venomalia/UniversalDynamicInput/wiki/Supported-Games), Dolphin will generate and load the new button textures.
    - If you have any problems take a look at our [troubleshooting](../wiki/Problem-solving#troubleshooting) guide.
