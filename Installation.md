### Contents
- [Windows](#Windows)
- [Linux, Steam Deck](#Linux)
- [macOS](#macOS)
- [Android](#Android)

## Requires
- At least Dolphin 5.0-12801 recommended **5.0-15214** or [newer](https://dolphin-emu.org/download/), PrimeHack 1.0.5 also has support.
  > for Linux, you have to [compile Dolphin yourself](https://github.com/dolphin-emu/dolphin/wiki/Building-for-Linux).
- The last [release](https://github.com/Venomalia/UniversalDynamicInput/releases/latest) of UniversalDynamicInput.
  > You must remove older versions to install a new one!
- At least one Supported [Input Device](../wiki/Supported-Input-Devices) and [Game](https://github.com/Venomalia/UniversalDynamicInput/wiki/Supported-games).

## Windows:
1. Place the **DynamicInputTextures** folder into Dolphin's **Load** directory:
   - You can find the load folder if you navigate in dolphin to `File` > `Open User Folder` and navigate to the `Load` folder.
   - The path should now look like this `.\Load\DynamicInputTextures`
1. Open Dolphin, enter `Graphics` > `Advanced` tab > Check **`Load Custom Textures`**.
1. The Internal Resolution should be 2 or **more**, enter `Graphics` > `Enhancements` tab > increase **`Internal Resolution`** above 1x.
1. As soon as you start a [supported game](../wiki/Supported-Games), Dolphin will generate and load the new button textures.  
    > If you have any problems take a look at our [troubleshooting](../wiki/Problem-solving#troubleshooting) guide.

### Clone 
It is also possible to [clone](https://git-scm.com/docs/git-clone) this repository to `Load/DynamicInputTextures`

## Linux:
1. Place the **DynamicInputTextures** folder into Dolphin's **Load** directory,
   - This should be located at `~/.local/share/dolphin-emu/Load` (or `~/.dolphin-emu/Load` depending on your system)
1. Open Dolphin, enter `Graphics` > `Advanced` tab > Check `Load Custom Textures`.
1. The Internal Resolution should be 2 or **more**, enter `Graphics` > `Enhancements` tab > increase **`Internal Resolution`** above 1x.
1. As soon as you start a [supported game](../wiki/Supported-Games), Dolphin will generate and load the new button textures.  
    > If you have any problems take a look at our [troubleshooting](../wiki/Problem-solving#troubleshooting) guide.

### Clone 
It is also possible to [clone](https://git-scm.com/docs/git-clone) this repository to `~/.dolphin-emu/Load/DynamicInputTextures` or  
`~/.local/share/dolphin-emu/Load/DynamicInputTextures` depending on your system

## macOS:
1. Place the **DynamicInputTextures** folder into Dolphin's **Load** directory,
   - Standard directory,`~/Library/Application Support/Dolphin/Load`
1. Open Dolphin, enter `Graphics` > `Advanced` tab > Check `Load Custom Textures`.
1. The Internal Resolution should be 2 or **more**, enter `Graphics` > `Enhancements` tab > increase **`Internal Resolution`** above 1x.
1. As soon as you start a [supported game](../wiki/Supported-Games), Dolphin will generate and load the new button textures.  
    > If you have any problems take a look at our [troubleshooting](../wiki/Problem-solving#troubleshooting) guide.

### Clone 
It is also possible to [clone](https://git-scm.com/docs/git-clone) this repository to `~/Library/Application Support/Dolphin/Load`


## Android:
### **Not supported.**
Currently there are no plans to change that.
