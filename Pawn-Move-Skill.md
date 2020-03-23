This page describes how to use the [Pawn Move Skill Library](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua), a utility to improve compatibility between mech mods with custom mech move skills, and pilot mods with skills that affect mech movement.

## Pilot Mod Usage

To use this library in a pilot mod, download the [latest version](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua) and paste it in `<your mod>/scripts/libs`. This library does not need any code run during initialization.

To use it in a skill, add the following lines to the top of the skill Lua file:
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local pawnMove = require(path .."libs/pawnMoveSkill")
```
This library has different usage based on the complexity of the move skill, click the headers to be directed to detailed information on that type of usage.

### [Basic skills](Pawn-Move-Skill-|-Basic-Pilot-Skills)

Basic usage is sufficient if:
* Your pilot skill's `GetTargetArea` adds or removes specific spaces from the vanilla target area. Note this is only valid if the extra spaces are independent of move speed.
* Your pilot skills `GetSkillEffect` only requires adding extra effects to the end of the `SkillEffect`
* You do not utilize Lemonymous's [weaponPreview library](/Lemonymous/ITB-modding-libraries/tree/master/weaponPreview). See [here](Pawn-Move-Skill-|-Weapon-Preview-Compatibility) for more information on this compatibility.

### [Extended skills](Pawn-Move-Skill-|-Extended-Pilot-Skills)

Extended usage is sufficient if:
* Your pilot skill changes the pawn's move speed or needs to check if point is reachable by a particular movement speed. 
* Your pilot skill requires adding skill effects before movement.
* You utilize Lemonymous's weaponPreview library.

Using extended functions requires the mech mod to add specific compatibility with the Pawn Move Skill library, so if your code can be cleanly written as a basic skill that may be preferred.

### [Custom functions](Pawn-Move-Skill-|-Custom-Functions)

If your move skill's behavior requires vanilla movement to function properly, you can create a custom move skill function. This will allow the mech to manually add compatibility for your pilot movement skill, and allows you to skip custom logic if they do not have support for your skill.

Custom functions should be avoided if possible as they require specific compatibility on the part of the mech mod to support.

## [Mech Mod Usage](Pawn-Move-Skill-|-Mech-Mods)

This library does not need to be directly included to use in mech mods with custom move skills. Instead, mech mods can make a few small changes to make their move skills compatible with this library. The link in the header gives more details.

If your mech mod does not add any custom pawn movement skills, no extra compatibility is needed.