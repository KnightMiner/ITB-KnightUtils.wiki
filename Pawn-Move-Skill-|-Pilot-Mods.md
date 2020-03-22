To use this library in a pilot mod, download the [latest version](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua) and paste it in `<your mod>/scripts/libs`. This library does not need any code run during initialization. To use it in a skill, add the following lines to the top of the file:
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local pawnMove = require(path .."libs/pawnMoveSkill")
```
This library has different usage based on the complexity of the move skill, click the headers to be directed to detailed information on that type of usage.

## [Basic skills](Pawn-Move-Skill-|-Pilot-Mods-|-Basic-Skills)

Basic usage is sufficient if 
* Your pilot skill's `GetTargetArea` adds or removes specific spaces from the vanilla target area. Note this is only valid if the extra spaces are independent of move speed.
* Your pilot skills `GetSkillEffect` only requires adding extra effects to the end of the `SkillEffect`
* You do not utilize Lemonymous's [weaponPreview library](/Lemonymous/ITB-modding-libraries/tree/master/weaponPreview).