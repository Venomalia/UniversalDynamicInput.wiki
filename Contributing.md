This guide is intended for users who want to contribute to this project. It describes how a pack must be designed and formatted to fit this project.

## Licensing.
If you contribute to this project, you agree that your contribution will be licensed under CC BY 4.0.

## Pack format
```
\__ <PACKAGE NAME>
   \__ _gameids
   \__ unuse
   \__ <CUSTOM STYLE>
```
- ###### [Example](https://github.com/Venomalia/UniversalDynamicInput/tree/main/Mario%20Party%202)
## Package name
`<NAME>_<VERSION>`
- `<NAME>` = Title of the game in english.
- `<VERSION>` = if it is for a specific version, it must be added to the name.

#### JSON files go here
`output_<STYLE>.json`
- `<STYLE>` = the name of the used style.
- the section `generated_folder_name` should be `#Generated_<PACKAGE NAME>`

#### JPG files go here
all base textures that should be exchanged are here

## _gameids 
This folder must exist with at least an empty `<GAMEID>.txt` in it

## unuse
This folder is optional and should only contain data that will not be used directly.

## CUSTOM STYLE
Custom styles are optional

```
\__ <STYLE>
   \__ <DEVICE>
   \__ Original
```
- `<STYLE>` = the name of the style.

#### Devices
should be present for each device that is also present in #DefaultDevices
- `<DEVICE>` = the name of the device.
- jpg files go here

#### Original
can optionally be used for the base textures.