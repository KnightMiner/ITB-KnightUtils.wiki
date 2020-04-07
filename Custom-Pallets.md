The Custom Pallet library handles adding custom mech pallets to Into the Breach in an efficient way. It will automatically migrate both vanilla pallets and pallets added by other libraries such as FURL to use this library.

Note that this library is currently in Beta as I plan to implement a pallet chooser UI similar to the pilot chooser. It should automatically work with the latest version once I implement the UI, but until then please let me know on the Into the Breach discord if you use this library so I can contact you if I have to change anything. Once I have the UI functioning I intend to take this out of beta and I'll remove this notice.

## Importing

To use this library in a mod, download the [latest version](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPallets.lua) and paste it in `<your mod>/scripts/libs`.

The library can be loaded using the following two lines:
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local sprites = require(path .. "libs/customPallets")
```
Or within the `init` function during load:
```lua
local sprites = require(self.scriptPath .. "libs/customPallets")
```

Note that if the library was already loaded by another mod, calling this function will give you the latest loaded version and skip loading a second copy.

## Main functions

Most of the usage of this library only requires the following two functions:

### [`pallets.addPallet(...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPallets.lua#L271-L277)

This function takes any number of pallets as a parameter. A pallet is simply a table with the following keys:
* **ID**: Unique ID string for this pallet.
  * To ensure uniqueness, it is recommended to prefix the pallet ID with the mod or author name.
  * If two mods register a pallet with the same ID, the second one is skipped. This allows multiple mods to share the same pallet without adding duplicates to the UI.
* **Name**: Display name for this pallet.
  * This does not need to be unique, and is used for the pallet's name in UIs.
  * Using the squad's name is recommended.

Additionally, the pallet contains 8 color keys. Each color is a table containing three numbers for the red, green, and blue values, for example `{255, 128, 0}` would give an orange. The following colors are available:
* **PlateHighlight**: Used for lights and other elements
* **PlateLight**, **PlateMid**, **PlateDark**: Colors used for primary details, such as plating.
* **PlateOutline**: Color used for borders around the mech.
* **PlateShadow**: Color used for dark areas.
* **BodyHighlight**, **BodyColor**: Colors used for secondary details, such as weapons.

#### Rift Walker Pallet

Colors used by the Rift Walker pallet are shown in the table below (credit to Alcom Isst for the image):

![Color Guide by Alcom Isst](https://media.discordapp.net/attachments/429372540776087592/656314309361664000/ITB_Color_Guide.png)

#### Example

The following example adds in a copy of Rusting Hulks' pallet:

```lua
pallets.addPallet({
  ID   = "RustingHulks", -- must be unique across mods
  Name = "Rusting Hulks", -- recommend using the squad name
  PlateHighlight = { 91, 255, 125},
  PlateLight     = {203, 123,  53},
  PlateMid       = {150,  58,  28},
  PlateDark      = { 73,  36,  28},
  PlateOutline   = { 32,  19,  16},
  PlateShadow    = { 28,  28,  29},
  BodyColor      = { 58,  51,  42},
  BodyHighlight  = {104,  97,  89}
})
```

The following example adds in two pallets at the same time:
```lua
pallets.addPallet(
  {
    ID   = "RustingHulks",
    Name = "Rusting Hulks",
    PlateHighlight = { 91, 255, 125},
    PlateLight     = {203, 123,  53},
    PlateMid       = {150,  58,  28},
    PlateDark      = { 73,  36,  28},
    PlateOutline   = { 32,  19,  16},
    PlateShadow    = { 28,  28,  29},
    BodyColor      = { 58,  51,  42},
    BodyHighlight  = {104,  97,  89}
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

### [`pallets.getOffset(id)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPallets.lua#L136-L141)

Gets the image offset associated with a specific pallet ID. Used mainly in the pawn constructor.

#### Example

Sets the pawn to use the vek colors pallet defined above.

```lua
FakeVek = Pawn:new {
  Name = "Fake Vek",
  ImageOffset = pallets.getOffset("VekColors"),
}
```

## Other notable functions

These functions are less commonly used, but are mentioned here in case they are needed.

### [`pallets.getMapName(id)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPallets.lua#L126-L131)

Gets the name of the colormap for the given ID, or `nil` if no pallet exists with that ID. For pallets migrated from other libraries, this will display the pallet ID instead of the name.

### [`pallets.getOffsetID(offset)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/customPallets.lua#L114-L120)

This gets the colormap ID associated with an image offset from a pawn, or `nil` if the offset has no pallet. This is useful to determine which pallet a pawn is using.

## Migrating from FURL

If you previously used FURL for your pallet loading, only two changes are required:
### Creating pallets

Move any FURL objects with `Type = "color"` to `sprites.addPallet()`. You can remove `Type` and `PawnLocation`. The `Name` key given to FURL will probably be appropriate for your pallet ID, then set `Name` to something with whitespace.

The following pallet from Freezing Inferno:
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

Can instead be written as:
```lua
pallets.addPallet({
  ID = "FreezingInferno",
  Name = "Freezing Inferno",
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

### Getting pallets

Replace any calls to `FURL_COLORS` with `pallets.getOffset()`. Using the previous example from Freezing Inferno,

```lua
Example = Pawn:new {
  Name = "Example Pawn",
  ImageOffset = FURL_COLORS.FreezingInferno,
}
```
Becomes:

```lua
Example = Pawn:new {
  Name = "Example Pawn",
  ImageOffset = pallets.getOffset("FreezingInferno"),
}
```

### Other sprite loading

Every time FURL is loaded, it will copy all pallets into its local pallet list and override the vanilla functions to get pallets, regardless of whether you add any pallets using FURL. Consider when migrating pallets from FURL to also migrate your sprite loading to my [[Sprites]] library. It has all the functionality of FURL and other useful functions.