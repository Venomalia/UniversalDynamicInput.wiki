
## Standardized styles
- Defaultstyle
- Defaultstyle_Pressed
- Flat
- Flat_Pressed
- Simple-Default
- Text-Default
- Text-Outlines

## Styles preview

|Defaultstyle|Defaultstyle_Pressed|Flat|Flat_Pressed|Simple-Default|Text-Default|Text-Outlines|
|---|---|---|---|---|---|---|
|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/XBOX%20ONE/Defaultstyle/Button%20A.png" width="80"/>| <img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/XBOX%20ONE/Defaultstyle_Pressed/Button%20A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/XBOX%20ONE/Flat/Button%20A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/XBOX%20ONE/Flat_Pressed/Button%20A.png" width="80"/>| <img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/XBOX%20ONE/Simple-Default/Button%20A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/XBOX%20ONE/Text-Default/Button%20A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/XBOX%20ONE/Text-Outlines/Button%20A.png" width="80"/>|
|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/DualShock4/Defaultstyle/Cross.png" width="80"/>| <img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/DualShock4/Defaultstyle_Pressed/Cross.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/DualShock4/Flat/Cross.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/DualShock4/Flat_Pressed/Cross.png" width="80"/>| <img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/DualShock4/Simple-Default/Cross.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/DualShock4/Text-Default/Cross.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/DualShock4/Text-Outlines/Cross.png" width="80"/>|
|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Keyboard%20Mouse/Defaultstyle/A.png" width="80"/>| <img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Keyboard%20Mouse/Defaultstyle_Pressed/A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Keyboard%20Mouse/Flat/A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Keyboard%20Mouse/Flat_Pressed/A.png" width="80"/>| <img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Keyboard%20Mouse/Simple-Default/A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Keyboard%20Mouse/Text-Default/A.png" width="80"/>|<img src="https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Keyboard%20Mouse/Text-Outlines/A.png" width="80"/>|

## Style templates
The templates are located in [DynamicInputTextures/#Assets](https://github.com/Venomalia/UniversalDynamicInput/tree/main/%23Assets), they are a main part of every pack.
### UniversalDIT_`<Style Name>`.json
   > are the standard versions and should normally be used.
### UniversalDIT_Mirror_`<Style Name>`.json
   > is intended for mirrored textures
### UniversalDIT_`<Style Name>`_Pressed.json
   > they are only available for `Defaultstyle` and `Flat` they are intended for pressed buttons.

### Special features
   > this applies to the style with `Pressed` or `EX` at the end.
- The sticks directions are exchanged with the [neutral](https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Switch_Joy-Con/Defaultstyle_Pressed/Left%20Stick.png) version.
- The Dpad direction up and right are exchanged with the [neutral](https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Switch_Pro%20Controller/Defaultstyle_Pressed/Pad.png) version.
- The Dpad direction down are exchanged with the [up & down](https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Switch_Pro%20Controller/Defaultstyle_Pressed/Pad%20NS.png) variant.
- The Dpad direction left are exchanged with the [left & right](https://github.com/Venomalia/UniversalDynamicInput/blob/main/%23DefaultDevices/Switch_Pro%20Controller/Defaultstyle_Pressed/Pad%20EW.png) variant
#### Devices texture
- All our styles have a `Device` key that can be used to change the device texture.

## Custom styles
are only intended for the respective pack and are not based on any template.
you can find the details [here](https://github.com/Venomalia/UniversalDynamicInput/wiki/Pack-Format#custom-style-folder).