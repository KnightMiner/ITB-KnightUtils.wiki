## Image Bit Depth Too Low

Either the modloader or Into the Breach itself supports a minimum bit depth of 8 in PNG images. Some PNG editors, such as Paint.NET, support saving with 4-bit depth, and will automatically select that depth if possible. This causes an image to load just fine with `modApi:appendAsset()` and to appear fully invalid, while still showing as missing in game.

### Verify

To verify this is the problem, right click on the image and click "properties". Under the "Details" tab, you should see "Bit depth".

### Fixing

If using Paint.NET, simply click "Save As", and when the image settings box pops up, manually select 8-bit depth instead of leaving it on auto.

## Errors calling `GetTargetArea` or `GetSkillEffect` within another skill

Some libraries hook into `GetTargetArea` and `GetSkillEffect` to provide extra functionality, but this can lead to issues such as those libraries not fully working or in some cases stack overflows if you try to call these functions within another skill.

### Verify

Within a `GetTargetArea` or `GetSkillEffect` function, you call either `SomeSkill:GetTargetArea(p1)` or `SomeSkill:GetSkillEffect(p1, p2)`.

### Fixing

If you are simply inheriting from another skill, just create the function as a local variable:
```lua
local parentGetSkillEffect = SomeSkill:GetSkillEffect
function MySkill:GetSkillEffect(p1, p2)
  local ret = parentGetSkillEffect(self, p1, p2)
  -- do stuff
  return ret
end
```

If you need to dynamically call a skill, thats a lot more difficult. If its a known list, you can ask the mod author to implement a method by a different name for you to safely call, such as is used for [calling pawn move skills](/KnightMiner/ITB-KnightUtils/wiki/Pawn-Move-Skill-|-Weapon-Preview-Compatibility). If it needs to be any skill effect generically, there is currently no way to prevent errors.