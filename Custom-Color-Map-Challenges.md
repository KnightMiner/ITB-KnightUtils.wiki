This page describes a few of the challenges associated with adding custom color maps, and how they were solved in the [[Custom Palettes]] library. It is focused on the idea of implementing this functionality directly into the mod loader.

## Overriding `GetColorMap` and `GetColorCount`

The list of color maps is not global, meaning in order to add to it, either the modloader needs to make it global, or both `GetColorMap` and `GetColorCount` need to be overridden. So it loads in time, this must happen before `resource.dat` is loaded, so during mod initialization at latest. Into the Breach 1.2 also provided us with a new function, `GetMechColorsInTexture`, which defaults to returning `GetColorCount`. At this time it is unused by mods.

### Color Indexes

Mods need access to the color map index during initialization to properly set the color map in a pawn. This index needs to be unique, and cannot change at a later time, so it is not possible to simply delay adding color map until mods are finished loading.

### Library Compatibility

Mod libraries often will override these two functions, meaning if the modloader overrides it, there is a chance a mod will replace the modloader's override later. In order to take control again, it is necessary to migrate any maps added by other libraries to prevent them from being lost.

The custom palettes library solves this by overriding the two functions every time a new color map is added. To make it more efficient, it stores a reference to its original override and uses that reference to check if another mod made an override.

## Animation Updates

In order for mech sprites to be properly generated, all animations that use color maps need to have the `Height` updated. Most color map libraries will update animations every time a new color map is added, though it really only needs to be done before `resource.dat` is saved.

The following animations need to be updated with the new color map count:
* `ANIMS.MechColors`: Field containing the number of colors. Appears unused after loading, but consistency is important
* `ANIMS.MechUnit.Height`: Base animation object, extended by all mech animations.
* `ANIMS.MechIcon.Height`: Base UI animation object for mech animations.

In addition, many color map libraries will iterate the entire animations table and needlessly update the `Height` for all mech animations (which is otherwise inherited), meaning those heights need to be updated again by the modloader feature. The safe criteria is any animation where `Image` starts with `units/player` needs an updated height.

## Hangar Support

The hangar UI only supports up to 11 color maps: 8 for the main squads, 1 for the secret squad, and 2for custom and random squad. Any additional color maps will be added to the UI, but will be locked and cannot be selected. This means that any color maps added after the first 2 will be unavailable in the hangar.

There are two potential solutions to this: a color map sorter, and a custom UI.

### Color Map Sorter

For the color map sorter, `GetColorCount` will be limited to returning at most 11 when `sdlext.isHangar()` is true.

Additionally, a new mod options UI is added to resort color maps. In order to sort color maps, all existing pawns type classes must have their image offset updated to prevent mechs from defaulting to the wrong color. It will also break colors in existing save games, and requires a restart after sorting. To allow saving the order, color maps will need a unique ID.

### Custom Color Map UI

Ideally, we would just provide a mod loader UI to select the color map for the mech. The challenge is we currently lack a way to set the color map of a mech in the hangar, so getting the preview to update is difficult.