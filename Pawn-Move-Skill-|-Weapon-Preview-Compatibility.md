## Issue description

The weapon preview library modifies all global skill's `GetTargetArea` and `GetSkillEffect` to set required information before the function begins, such as the current weapon ID. While this is normally not a problem, when nesting different skills inside one another, such as a pilot move skill calling a pawn move skill, the weapon ID becomes incorrect, breaking usages in pilot move skills. This does not appear to cause problems with uses of the weapon preview mod in pawn move skills

## Logic breakdown

To help explain the issue a bit further, here is the resulting logic of what happens when a pilot move skills calls a pilot move skill:
```
Game calls move function
  Move calls pilot move skill
    Weapon preview wrapper sets weapon ID to pilot move skill
    Pilot move skill calls pawn move skill
      Weapon preview wrapper sets weapon ID to pawn move skill
    Pilot move skill continues with weapon preview weapon ID set to pawn move skill
```

## Workaround

The weapon preview library only modifies `GetTargetArea` and `GetSkillEffect`, meaning we can safely call `GetTargetAreaExt` and `GetSkillEffectExt`. As a result, the Pawn Move Skill library will automatically try to substitute calls to these functions with the extended versions.

If your pilot skill uses the weapon preview library and you want to ensure we are calling the extended functions, you can add the following logic to the start of the function:
```lua
function CustomSkill:GetTargetArea(p1)
  if not pawnMove.IsTargetAreaExt() then
    return pawnMove.GetTargetArea(p1)
  end
  -- run logic move logic including previewer methods and pawnMove.GetTargetArea safely
end
```