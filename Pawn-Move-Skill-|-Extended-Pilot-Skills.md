## [`pawnMove.IsTargetAreaExt()`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L152-L156)

This function is a compatibility check to determine if the pawn supports calling extended movement functions. It will return true if the pawn does not have a custom movement skill, the pawn has a custom movement skill but does not replace `GetTargetArea`, or if the pawn has a custom movement skill and implements `GetTargetAreaExt`.

You should call this function before calling `pawnMove.GetTargetArea` with the extra move parameter to ensure the pawn supports it. In most cases, both `GetTargetArea` and `GetSkillEffect` should defer to the pawn's move skill if extended functionality is unsupported, to prevent forcing that pawn to use vanilla movement.

## [`pawnMove.IsSkillEffectExt()`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L161-L165)

This function is also a compatibility check. It will return true if the pawn does not have a custom movement skill, the pawn has a custom movement skill but does not replace `GetSkillEffect`, or if the pawn has a custom movement skill and implements `GetSkillEffectExt`.

You should call this function before calling `pawnMove.GetSkillEffect` with the extra `ret` parameter to ensure the pawn supports it. In most cases, both `GetTargetArea` and `GetSkillEffect` should defer to the pawn's move skill if extended functionality is unsupported, to prevent forcing that pawn to use vanilla movement.

### Example - Disabling custom logic if not extended

```lua
function CustomSkill:GetTargetArea(p1)
  local ret = pawnMove.GetTargetArea(p1)
  -- disable as we need the extended skill effect for GetSkillEffect
  if not pawnMove.IsSkillEffectExt() then
    return ret
  end

  -- extra space logic
  return ret
end

function CustomSkill:GetSkillEffect(p1, p2)
  if not pawnMove.IsSkillEffectExt() then
    return pawnMove.GetSkillEffect(p1, p2)
  end

  local ret = SkillEffect()
  -- run logic requiring extended skill effect
  return ret
end
```

## [`pawnMove.GetTargetArea(p1, move)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L97-L105)

If the pawn supports extended `GetTargetArea`, a second parameter is added to `pawnMove.GetTargetArea` to set the pawn's move speed. If this parameter is unset, it defaults to `Pawn:GetMoveSpeed()`.

This function in addition to getting a list of available spaces can be utilized to determine whether a pawn moved beyond a certain speed.

### Example - Faster mech

The example code below increases a pawn's target area to 1 more than the pawn's default movement speed.
```lua
function CustomSkill:GetTargetArea(p1)
  return Board:GetReachable(p1, Pawn:GetMoveSpeed()+1, Pawn:GetPathProf())
end
```
This code can be made compatible with pawn movement skills with the following tweak:
```lua
function CustomSkill:GetTargetArea(p1)
  -- check if the pawn supports extended calling, if not return default area
  if not pawnSkill.IsTargetAreaExt() then
    return pawnSkill.GetTargetArea(p1)
  end
  return pawnSkill.GetTargetArea(p1, Pawn:GetMoveSpeed()+1)
end
```

### Example - Check move speed used

The following example is a check for if a pawn moved more than 1 space based on the pawn's movement skill:
```lua
function movedTwoPlus(p1, p2)
  local movement = pawnSkill.GetTargetArea(p1, 1)
  return not list_contains(extract_table(movement), p2)
end
```

## [`pawnMove.GetSkillEffect(p1, p2, ret)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L110-L118)

If the pawn supports extended `GetSkillEffect`, it adds a third parameter to allow passing in an existing skill effect instance. This allows running the pawns `GetSkillEffect` in the middle or at the end of a custom pilot skill. If the parameter is unset, it defaults to `SkillEffect()`

### Example - Start and end splash animation

Using the example from the basic skill of a splash animation, we can now add a splash animation before moving in addition to the one after moving:
```lua
function CustomSkill:GetSkillEffect(p1, p2)
  local ret
  -- if the skill is extended, add a splash animation before
  if pawnSkill.IsSkillEffectExt() then
    ret = SkillEffect()
    local damage = SpaceDamage(p1, 0)
    damage.sAnimation = "Splash"
    ret:AddDamage(damage)
    pawnMove.GetSkillEffect(p1, p2, ret)
  else
    -- if not extended, skip the first splash
    ret = pawnMove.GetSkillEffect(p1, p2)
  end

  -- add splash after
  local damage = SpaceDamage(p2, 0)
  damage.sAnimation = "Splash"
  ret:AddDamage(damage)
  return ret
end
```

## Real example

Some examples usages of this library exist in [tosx's Cauldron Pilots](https://subsetgames.com/forum/viewtopic.php?f=25&t=34325):
* Alain Mormont's `DriftSkill`: Mech can increase move by 1 or 2, but decrease move by the same amount next turn.

Download that mod and check the file `Scripts/skills.lua` for examples.