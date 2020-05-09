This page describes how to use the [Sprites Library](/KnightMiner/ITB-KnightUtils/blob/master/libs/sprites.lua), a utility to make loading images and adding animations simpler.

## Importing

To use this library in a mod, download the [latest version](/KnightMiner/ITB-KnightUtils/blob/master/libs/sprites.lua) and paste it in `<your mod>/scripts/libs`. This library does not need any code run during initialization.

The library can be loaded using the following two lines.
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local sprites = require(path .."libs/sprites")
```

Note that these functions will only work properly during initialization as images cannot be added after init.

## [`sprites.addSprite(path, filename)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/sprites.lua#L12-L17)

This function is a wrapper around `modApi:appendAsset()` to load a resource from the `img` folder in your mod to the same path in Into the Breach resources. `path` is the name of the folder containing your resource, while `filename` is the name of the image to load, without `.png`.

### Example

```lua
sprites.addSprite("weapon", "custom_weapon.png")
```
Load the image from your mod's `img/weapon/custom_weapon.png` and allow it to be accessed in game as `weapon/custom_weapon.png`.

## [`sprites.addAchievement(name, objectives)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/sprites.lua#L25-L30)

This function is a convenient way to load images for Lemonymous's [Achievements Library](/Lemonymous/ITB-achievements). Calling it with just the `name` parameter will add two sprites: a regular image by the name and an image suffixed with `_gray`. Achievements images should be in the folder `img/achievements` to load from this function.

The second parameter, `objectives`, allows passing in an array of extra images to load, for achievement sub-objective images.

### Examples

```lua
sprites.addAchievement("victory")
```
Loads two images: `achievements/victory.png` and `achievements/victory_gray.png`.

```lua
sprites.addAchievement("victory", {"easy", "normal", "hard"})
```
Load five images: `achievements/victory.png`, `achievements/victory_gray.png`, `achievements/victory_easy.png`, `achievements/victory_normal.png`, and `achievements/victory_hard.png`.

## [`sprites.addAnimation(path, name, settings)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/sprites.lua#L52-L58)

This function will add a new animation object to the game. `path` functions identically to the parameter for `addSprite()`. `name` is used both as the sprite filename and the animation name.

`settings` is an optional table for animation properties. This function will automatically set the animation's image. In addition to regular animation settings, you can optionally pass in `Base` to extend an existing animation, rather than the default `ANIMS.Animation`

### Examples

```lua
sprites.addAnimation("effects", "custom_push")
```
Adds the animation `ANIMS.custom_push` using the image `img/effects/custom_push.png`.

```lua
sprites.addAnimation("effects", "custom_push", {NumFrames = 4})
```
Same animation as above, but sets the number of frames for the animation to 4.

```lua
sprites.addAnimation("effects", "custom_push", {Base = "airpush_0"})
```
Creates the animation by extending `ANIMS.airpush_0` instead of `ANIMS.Animation`

## [`sprites.addIcon(path, name, location)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/sprites.lua#L71-L76)

Adds a sprite as a skill effect icon. `location` must be a point of pixel offsets for the icon. Equivalent to adding a sprite and manually updating `Locations`.

### Example

Adding an icon as follows:

```lua
sprites.addIcon("combat/icons", "icon_deploy_mine", Point(-13,14))
```

Allows you to call the icon in a `SpaceDamage` as follows:

```lua
local damage = SpaceDamage(point, 0)
damage.sImageMark = "combat/icons/icon_deploy_mine.png"
ret:AddDamage(damage)
```

## Unit animations

### Types
This library adds four functions for loading unit animations based on the type:
* `sprites.addMechs()`: Loads player mech sprites from `units/players`. Mechs are unique as they generate images for each mech color and include a hanger sprite
* `sprites.addMissionUnits()`: Loads friendly, non-mech units from `units/mission`. Unlike mechs, these units do not generate additional colors.
* `sprites.addEnemyUnits()`: Loads enemy sprites `units/aliens`. These units have three variants, regular, alpha, and boss, stacked vertically for each sprite.
* `sprites.addBotUnits()`: Loads enemy bot sprites from `units/snowbots`. Unlike enemy sprites, these units only contain a singular variant in each sprite.

### Format

All of these functions can be called by passing any number of "unit animation tables" as parameters. A unit animation table contains a key `Name` for the unit animation name. This is the same name that gets passed in for `Image` on the `Pawn` object and will be used as the base name for all loaded sprites.

#### Optional animations

In addition to name, the object supports optional keys for different animation types. Each key can be set to a table of animation data and the library will automatically load the relevant image and create the animation object.

The image loaded for each key will be based on the `Name` key suffixed by the value in the `suffix` column. As an example, for a mech pawn named `example`, the default is `units/player/example.png`, while the animated variant loads from `units/player/example_a.png`.

| Key | Suffix | Usage |
|:----|:-------|:------|
| `Default` || Default image with no suffix. Used when the unit is frozen and during movement.<br>Typically includes `PosX` and `PosY` to position the sprite. |
| `Icon` | `_ns` | Image used in UIs, such as the mech selector and the sidebar for units the player can control. |
| `Animated` | `_a` | Ambient animation when the mech is standing still.<br>In addition to positions, should include the `NumFrames` key to set the frame count (defaults to 1). |
| `Submerged` | `_w` | Image to use when the unit is in water. Not required if the unit is not massive. |
| `Death` | `_death` | Animation to play when the unit is killed.<br>Should typically include `Loop = false`, `Time`, and `NumFrames` to control the animation and ensure it does not repeat. |
| `Broken` | `_broken` | Image to use when the unit is broken. Only used for units that leave a corpse, such as mechs or the train. |
| `SubmergedBroken` | `_w_broken` | Image used when the unit is broken in water. |
| `Emerge` | `_emerge` | Image used when a vek is emerging. |
| `Disabled` | `_off` | Image used when unit is disabled. Most commonly seen from bots emerging from robot factories. |

Generally, you should include the following animations and the relevant sprites based on your type:
* Mechs: `Default`, `Animated`, `Broken`, `Submerged`, `SubmergedBroken`, `Icon`
* Mission: `Default`, `Animated`, `Death`, `Icon`
* Enemy: `Default`, `Animated`, `Death`, `Emerge`
* Bots: `Default`, `Animated`, `Death`,  `Disabled`

#### Hanger sprite

Mechs load an additional sprite suffixed with `_h` (for example, `units/player/example_h.png`), which used as an overlay while in the hanger. If you add a mech that does not need a hanger sprite, such as a deploy that has multiple pallet variants, you can set the `NoHanger` flag to `true` to skip loading the sprite.

### Example

Below is an example from Chess Pawns for adding the knight mech sprites:
```lua
sprites.addMechs({
  Name = "chess_knight",
  Default         = { PosX = -20, PosY = -15 },
  Animated        = { PosX = -20, PosY = -15, NumFrames = 5 },
  Submerged       = { PosX = -20, PosY =  -6 },
  Broken          = { PosX = -20, PosY = -15 },
  SubmergedBroken = { PosX = -20, PosY =  -6 },
  Icon            = {},
})
```

This will add images for the knight when frozen/moving, standing still, submerged in water, broken, broken in water, and in UIs. All of the units have positions set, which unfortunately are best determined through trial and error. The ambient animation lasts 5 frames, and no other images are animated.

This call would require the following images in `units/player`: `chess_knight.png`, `chess_knight_a.png`, `chess_knight_w.png`, `chess_knight_broken.png`, `chess_knight_w_broken.png`, `chess_knight_ns.png`. It also requires the the additional `chess_knight_h.png` since it is a mech.