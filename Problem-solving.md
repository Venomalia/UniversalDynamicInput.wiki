## Known Issues
- [InputSyntax]( https://wiki.dolphin-emu.org/index.php?title=Input_Syntax) are not supported, like **`` `button A`&`button B` ``**.
- Sticks, Dpad and motion controls are incomplete and currently difficult to implement with Dynamic Input Textures.
- Controls based on **text** can not be changed, affected are:
Mario Sunshine, Mario Kart Wii, F-Zero GX, Super Mario Galaxy1&2 and many more.

## Problem solving
### Dolphin closes when I try to start my game.
> Probably the pack is faulty, report the pack with the controller used.

### I See ? Buttens,
> This means that your controller is not recognised or the button cannot be assigned.
- [InputSyntax]( https://wiki.dolphin-emu.org/index.php?title=Input_Syntax) is not possible, only individual buttons are recognised.
- The contoler is not **port_1** for GC or **Wiimote_1** for Wii? Check Contoller settings.
- If you use BetterJoy, DS4Windows or any other DSUClient you have to name them [correctly](https://github.com/Venomalia/UniversalDynamicInput/wiki/Supported-Inputs-Devices#dsuclient).
- Your device is not [supported](https://github.com/Venomalia/UniversalDynamicInput/wiki/Supported-Inputs-Devices)?
- You have several controllers? currently only the first one is supported! use **"XInput_0_Gamepad"** not **"XInput_1_Gamepad"**

### I do not see any changes,
- is the game [supported](https://github.com/Venomalia/UniversalDynamicInput/blob/master/Games.md)?
- You use Dolphin 5.0-13603 or [newer](https://de.dolphin-emu.org/download/)?
- Are custom textures active? Open Dolphin, enter `Graphics` > `Advanced` tab > Check **`Load Custom Textures`**.
- Is everything installed [correctly](https://github.com/Venomalia/UniversalDynamicInput/wiki/Installation)?