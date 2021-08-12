This is a tutorial to show you how to create a Dynamic Input Texture package for Dolphin Emulator based on Universal Dynamic Input, it is intended for users who want to create their own package.

The following steps will probably be complicated at first. But once you get used to it, it will only take a few minutes.

## Create

1. [Dump the textures with Dolphin](https://github.com/Venomalia/UniversalDynamicInput/wiki/Dumping-Textures).

1. Increase the size of the textures. _This is **optional** but too small textures look very blurry_.
   - normally 400% for GC games and by 200% for Wii games.
   - nearest neighbor should be used as filter.
1. create the base package with [DolphinDynamicInputTextureCreator](https://github.com/Venomalia/DolphinDynamicInputTextureCreator/releases).
   - open the `#Assets\Pack Template.json` this makes it a little bit easier.
1. export the pack under `File` > `Export Dolphin Output to Location...`
1. open the exported **output.json** with any editor and set the **generated_folder_name** to `#Generated_` plus the name of the package.
1. add the content of one of the `#Assets\host_controls_<Style>.json` above the **output.json**
1. Create an empty `_gameids` folder in your package
1. create an empty `<GAMEID>.txt` in `_gameids` folder.
1. you should rename the `output.json` to `output_<STYLE>.json`
1. now you can test it.
### when your pack is ready you can [contribute](https://github.com/Venomalia/UniversalDynamicInput/wiki/Contributing) it to this project.