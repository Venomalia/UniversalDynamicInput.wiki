the DolphinDynamicInputTextureCreator tool helps us to create Dolphin readable packages in [JSON format](https://github.com/dolphin-emu/dolphin/blob/master/docs/DynamicInputTextures.md#dolphin-dynamic-input-textures-specification-v1). 

## Introduction
in this section all the functions needed to create a simple base package for UniversalDynamicInput are explained.

## Getting Started
- first of all you need this version of the [DolphinDynamicInputTextureCreator](https://github.com/Venomalia/DolphinDynamicInputTextureCreator/releases) tool. Extract the zip to a directory of your choosing.
- you need the [texture dumps](https://github.com/Venomalia/UniversalDynamicInput/wiki/Dumping-Textures) for the respective game.
now everything should be ready to start.

# Steps
Start the tool and navigate to `File` > `Open` and open the `pack Template.json` in folder `#Assets` this makes it a bit easier and faster.

## Add Textures
If `Get hash from filename` is not active, the hash must be entered manually.
1. At the bottom left there is a button `Add texture` which opens a file dialog.
2. now you should navigate to the folder with your texture dumps and import all the textures you want to replace.
   > the loaded textures are now listed in the left sidebar.

## Adding Emulated Controls
this step is not necessary if the Pack Template.json was opened.
here you can find more infos about [Adding Emulated Controls](https://github.com/iwubcode/DolphinDynamicInputTextureCreator/wiki/Tutorial#adding-emulated-controls).

## Defining Regions
Now comes the most important part, we need to add regions to our Dolphin textures to define where the key replacements will occur. We need to assign a corresponding emulated key to each key in the image.

### **select textures** 
now you can double click one of the loaded textures.
> it should now be displayed on the canvas.
- with the mousewheel the picture can be zoomed in and out

### Functions
above the window you will find the toolbar, from left to right you will find the following options.
- **Choose emulated control**
   > here you can choose from which device the textures come from.
- **And key**
   > here you can select the corresponding key.
- **Fill texture?**
   > this fills the image with the selected key
- **Grid**
   > This changes the grid and can simplify the work with large multi textures.

   > if you have scaled up the image, you can increase the size of the grid to hit only the original pixels.

### create regions
If the texture contains multiple keys, repeat this step for each one.
1. now you should set the **emulated control** and **key** to the button you want to replace.
1. try to drag the region manually with the mouse cursor.
   > if necessary you can now adjust the region.

   > with right click you can delete a region

## Adding the Replacement Textures
this step is not necessary for UniversalDynamicInput packages.
here you can find more infos about [Replacement Texture](https://github.com/iwubcode/DolphinDynamicInputTextureCreator/wiki/Tutorial#adding-the-replacement-textures).

## Generate content
the base package is now almost ready and only needs to be exported.
1. Navigate to `File` > `Export Dolphin output to a location...`.
1. as save location you should use `Load/DynamicInputTextures/` `<PACK NAME>`.

now you can go to [step 4](https://github.com/Venomalia/UniversalDynamicInput/wiki/Create-a-Package#create) to make the package ready to use.
