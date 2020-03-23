To become compatible with most pilot mods, mechs mods with custom movement skills simply need to add extended versions of their movement functions, as described in the following sections. Mech mods can also add special compatibility with more complex pilot mods by adding specific functions to their move skill.

Note that if your mech mod does not use custom movement skills, no extra compatibility is needed. Likewise, for units that do not support pilots, no compatibility is needed.

## `GetTargetAreaExt(p1, move)`

This function allows the pilot mod to pass in a specific move speed instead of using `Pawn:GetMoveSpeed()`. Note that the `move` parameter is optional, if not provided it should default to `Pawn:GetMoveSpeed()`. This function is only required if the move skill implements a custom `GetTargetArea`.

In most cases, all that is needed is defining `local move = move or Pawn:GetMoveSpeed()` and using that variable in all space calculations. `GetTargetAreaExt` is designed to be used directly in `GetTargetArea` to prevent redundant logic:
```lua
My_Pawn_Move_Skill = {}
function My_Pawn_Move_Skill:GetTargetAreaExt(p1, move)
  local move = move or Pawn:GetMoveSpeed()
  -- run standard custom move skill
end
function My_Pawn_Move_Skill:GetTargetArea(p1)
  return self:GetTargetAreaExt(p1)
end
```

## `GetSkillEffectExt(p1, p2, ret)`

This function allows the pilot mod to pass in an existing skill effect instead of creating a new one. It is used as there not a good way to extract data from a skill effect. Note that the `ret` parameter is optional, if not provided it should default to `SkillEffect()`. This function is only required if the move skill implements a custom `GetSkillEffect`.

In most cases, all that is required is replacing `local ret = SkillEffect()` with `local ret = ret or SkillEffect()`. `GetSkillEffectExt` is designed to allow calling it directly for `GetSkillEffect` to prevent redundant logic:
```lua
My_Pawn_Move_Skill = {}
function My_Pawn_Move_Skill:GetSkillEffectExt(p1, p2, ret)
  local ret = ret or SkillEffect()
  -- run standard custom move skill
end
function My_Pawn_Move_Skill:GetSkillEffect(p1, p2)
  return self:GetSkillEffectExt(p1, p2)
end
```
Additionally, for best compatibility with the movement parameter from `GetTargetAreaExt`, you should avoid calls to `Pawn:GetMoveSpeed()` and instead calculate it based on the selected space.

## Custom functions

Some mods have usecases that are more complex than either the regular or extended `GetTargetArea` or `GetSkillEffect` allow. In those cases, they may define a custom function to use in their mod. See [List of Custom Functions](Pawn-Move-Skill-|-List-of-Custom-Functions) for a full list.

## Real example

If you want to see an example of a custom pawn movement skill, see [Chess Pawns](/KnightMiner/ChessPawns):
* Knight movement skill logic under `scripts/skills/knight.lua`
* Rook movement skill logic under `scripts/skills/rook.lua`
* King movement skill logic under `scripts/skills/king.lua`
* See `scripts/pawns.lua` for pawn definitions