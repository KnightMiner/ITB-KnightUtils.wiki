**This library is deprecated. The Modloader provides its own hooks for adding custom palettes which should be used instead.**

The Custom Palette library handles adding custom mech palette to Into the Breach in an efficient way. It will automatically migrate both vanilla palettes and palettes added by other libraries such as FURL to use this library.

This library is currently in Beta while it is properly tested.

For an example mod that uses this, see [Lost Palettes](https://github.com/KnightMiner/ITB-LostPalettes). Note that mod choose to place the library in `scripts` instead of `scripts/libs` as it only contains two files.

## Importing

To use this library in a mod, download the [latest version](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPalettes.lua) and paste it in `<your mod>/scripts/libs`.

The library can be loaded using the following two lines:
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local palettes = require(path .. "libs/customPalettes")
```
Or within the `init` function during load:
```lua
local palettes = require(self.scriptPath .. "libs/customPalettes")
```
Note that if the library was already loaded by another mod, calling this function will give you the latest loaded version between both mods.

## Palette initialization

Most of the usage of this library only requires the following two functions:

### [`palettes.addPalette(...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPalettes.lua#L293-L299)

This function takes any number of palettes as a parameter. A palette is simply a table with the following keys:
* **ID**: Unique ID string for this palette.
  * To ensure uniqueness, it is recommended to prefix the palette ID with the mod or author name.
  * If two mods register a palette with the same ID, the second one is skipped. This allows multiple mods to share a palette if desired.
* **Name**: Display name for this palette in the selector UI.
  * This does not need to be unique, thus should be friendly to read.
  * Using the squad's name and the main color is recommended. Vanilla palettes are named like "Rift Walkers Olive".

The palette also requires 8 color keys. Each color is a table containing three numbers for the red, green, and blue values, for example `{255, 128, 0}` would give an orange. The following colors are required:
* **PlateHighlight**: Used for lights and other elements
* **PlateLight**, **PlateMid**, **PlateDark**: Colors used for primary details, such as plating.
* **PlateOutline**: Color used for borders around the mech.
* **PlateShadow**: Color used for dark areas.
* **BodyHighlight**, **BodyColor**: Colors used for secondary details, such as weapons.

#### Rift Walker Palette

Colors used by the Rift Walker palette are shown in the image below (credit to Alcom Isst for the image):

![Color Guide by Alcom Isst](https://media.discordapp.net/attachments/429372540776087592/656314309361664000/ITB_Color_Guide.png)

#### Example

The following example adds in a very lovely green palette:

```lua
palettes.addPalette({
  ID = "ACID_Vek",
  Name = "ACID Green",
  PlateHighlight = {214, 244, 209},
  PlateLight     = {116, 217, 100},
  PlateMid       = { 49, 143,  34},
  PlateDark      = { 21,  61,  14},
  PlateOutline   = {  9,  27,   6},
  PlateShadow    = { 37, 109,  26},
  BodyColor      = { 68, 198,  47},
  BodyHighlight  = {179, 234, 171},
})
```

The following example adds in two palettes at the same time:
```lua
palettes.addPalette(
  {
    ID = "ACID_Vek",
    Name = "ACID Green",
    PlateHighlight = {214, 244, 209},
    PlateLight     = {116, 217, 100},
    PlateMid       = { 49, 143,  34},
    PlateDark      = { 21,  61,  14},
    PlateOutline   = {  9,  27,   6},
    PlateShadow    = { 37, 109,  26},
    BodyColor      = { 68, 198,  47},
    BodyHighlight  = {179, 234, 171},
  },
  {
    ID   = "VekColors",
    Name = "Vek Coloring",
    PlateHighlight = {255, 197,  86},
    PlateLight     = {139, 121, 164},
    PlateMid       = { 85,  88, 112},
    PlateDark      = { 36,  41,  65},
    PlateOutline   = {  9,  22,  27},
    PlateShadow    = { 61,  64,  48},
    BodyColor      = {111, 125, 124},
    BodyHighlight  = {215, 255, 210}
  }
)
```

### [`palettes.getOffset(id)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPalettes.lua#L121-L126)

Gets the image offset associated with a specific palette ID. Used mainly in the pawn constructor.

#### Example

Sets the pawn to use the vek colors palette defined above.

```lua
FakeVek = Pawn:new {
  Name = "Fake Vek",
  ImageOffset = palettes.getOffset("VekColors"),
}
```

## Other library functions

These functions are less commonly used, but are provided in the library in case they are needed.

### [`palettes.getName(id)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPalettes.lua#L111-L116)

Gets the name of the palette for the given ID, or `nil` if no palette exists with that ID. For palettes migrated from other libraries, this will display the palette ID instead of the name.

### [`palettes.getOffsetID(offset)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPalettes.lua#L99-L105)

This gets the palette ID associated with the given image offset from a pawn, or `nil` if the offset has no palette. This is useful to determine which palette a pawn is using.

### [`palettes.getIndexID(offset)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPalettes.lua#L88-L93)

This gets the palette ID associated with the given palette index from a pawn, or `nil` if the index has no palette. This determines which ID a call to `GetColorMap` would return.

## Migrating from FURL

If you previously used FURL for your palette loading, only two changes are required to switch to this library
### Creating palettes

Move any FURL objects with `Type = "color"` to `palettes.addPalette()`. You can remove `Type` and `PawnLocation`. The `Name` key given to FURL will probably be appropriate for your palette ID, then set `Name` to a more friendly name.

#### Example
Take the following palette from Freezing Inferno:
```lua
require(self.scriptPath.."FURL")(self, {
  {
    Type = "color",
    Name = "FreezingInferno",
    PawnLocation = self.scriptPath.."pawns",
    PlateHighlight = {255,167, 99},
    PlateLight     = {156, 67, 82},
    PlateMid       = { 75, 50, 71},
    PlateDark      = { 34, 29, 40},
    PlateOutline   = { 15, 22, 16},
    PlateShadow    = { 34, 36, 34},
    BodyColor      = { 66, 91, 96},
    BodyHighlight  = { 90,140,150},
  }
})
```

To migrate, write it as follows
```lua
local palettes = require(self.scriptPath .. "libs/customPalettes")
palettes.addPalette({
  ID = "FreezingInferno",
  Name = "Freezing Inferno Fire and Ice",
  PlateHighlight = {255,167, 99},
  PlateLight     = {156, 67, 82},
  PlateMid       = { 75, 50, 71},
  PlateDark      = { 34, 29, 40},
  PlateOutline   = { 15, 22, 16},
  PlateShadow    = { 34, 36, 34},
  BodyColor      = { 66, 91, 96},
  BodyHighlight  = { 90,140,150},
})
```

### Getting palettes

Replace any calls to `FURL_COLORS` with `palettes.getOffset()`.

#### Example

Using the previous example from Freezing Inferno, the following pawn:
```lua
Example = Pawn:new {
  Name = "Example Pawn",
  ImageOffset = FURL_COLORS.FreezingInferno,
}
```
Becomes:
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local palettes = require(path .. "libs/customPalettes")
Example = Pawn:new {
  Name = "Example Pawn",
  ImageOffset = palettes.getOffset("FreezingInferno"),
}
```

### Other sprite loading

Every time FURL is loaded, regardless of if you use it to add palettes, it will copy all color maps into its local list and override the vanilla functions. Consider when migrating palettes from FURL to also migrate your sprite loading to my [[Sprites]] library. It has all the functionality of FURL, plus additional functionality for more unit types.