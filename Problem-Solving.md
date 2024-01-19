## Troubleshooting

### I do not see any changes.
- Is the game [supported](https://github.com/Venomalia/UniversalDynamicInput/wiki/Supported-Games)?
- Is your device [supported](../wiki/Supported-Input-Devices)?
- Are you using Dolphin **5.0-15214** or [newer](https://dolphin-emu.org/download/)?
- Are custom textures active?
   - Open Dolphin, enter `Graphics` > `Advanced` tab > Check **`Load Custom Textures`**.
- Is everything installed [correctly](https://github.com/Venomalia/UniversalDynamicInput/wiki/Installation)?
   - This pack must be placed in the Dolphin's _**Load**_ directory not in the _**Textures**_ folder.  
     The path should look like this `.\Load\DynamicInputTextures` not `.\Load\Textures\DynamicInputTextures`!
   - then Dolphin will generate the textures under `\Load\Textures\#Generated_<Game Name>`.  
     if the folder exists, please read the section [**I See `?` Buttons**](#i-see--buttons).
- Are you using controller profiles?
   - Remove any controller profiles from the game specific User Config, set the desired controller profile as the default for Dolphin, then start the game. This should then create the required game-specific custom-textures. Once working, you can revert the User Config change as well as the default controller profile. 

### I See `?` Buttons.
> This means that your controller is not recognised or the button cannot be assigned.
- [InputSyntax]( https://wiki.dolphin-emu.org/index.php?title=Input_Syntax) is not possible, only individual buttons are recognised.
- The controller is not **port_1** for GC or **Wiimote_1** for Wii? Check Controller settings.
- If you use BetterJoy, DS4Windows or any other **DSUClient** you have to name them [correctly](https://github.com/Venomalia/UniversalDynamicInput/wiki/Supported-Input-Devices#dsuclient).
- Your device is not [supported](../wiki/Supported-Input-Devices)?
- You have several controllers?
   - Currently only the first one is supported! Use **"XInput/0/Gamepad"** not **"XInput/1/Gamepad"**

### Dolphin closes when I try to start my game.
> Probably the pack is faulty, [report the pack](https://github.com/Venomalia/UniversalDynamicInput/issues/new/choose) with the controller used.

### [Contact us](../wiki#contact) if you can't find the problem.

## Known Issues
#### General Issues 
- [InputSyntax]( https://wiki.dolphin-emu.org/index.php?title=Input_Syntax) are not supported, like **`` `button A`&`button B` ``**.
- Sticks, Dpad and motion controls are incomplete and currently difficult to implement with Dynamic Input Textures.

#### Game-specific Issues
- **Kirby Air Ride**: A button must be symmetrical
- **Chibi robo**: The start button texture is also used as a pointer in the control menu.
- Controls based on **text** can not be changed.
  > Dragon's Lair 3D, Mario Kart Wii, F-Zero GX, Super Mario Galaxy1&2 and many more.
- Buttons that are divided into several textures.
  > Star Fox Adventures: HUD and many n64 games
- Some games use filters that make it difficult to provide optimal exchange graphics
  > FFCC Crystal Bearers, FIFA 15, Pikmin2