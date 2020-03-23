## [`pawnMove.GetTargetArea(p1)`](https://github.com/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L97-L105)

This function should replace any uses of `Board:GetReachable` in order to let the mech move skill determine reachable points. The function calls the mech move skill's `GetTargetArea` if present, or will automatically call vanilla logic if the mech has no move skill or does not replace `GetTargetArea`.

### Example - Teleport to 0,0
A simple example usage is if your move skill allows any mech to teleport to 0,0. Without this library, the code may look something like:
```lua
function CustomSkill:GetTargetArea(p1)
  local ret = Board:GetReachable(p1, Pawn:GetMoveSpeed(), Pawn:GetPathProf())
  local extra = Point(0,0)
  if not list_contains(extract_table(ret), extra) then
    ret:push_back(extra)
  end
  return ret
end
```
To take the mech's targetable spaces into account, the code can be changed to the following:
```lua
function CustomSkill:GetTargetArea(p1)
  local ret = pawnMove.GetTargetArea(p1)
  local extra = Point(0,0)
  if not list_contains(extract_table(ret), extra) then
    ret:push_back(extra)
  end
  return ret
end
```

## [`pawnMove.GetSkillEffect(p1, p2)`](https://github.com/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L110-L118)

This function is similar to `pawnMove.GetTargetArea`, except it replaces usages of `ret:AddMove` and `Board:GetPath` in `GetSkillEffect`. It simply calls the pawn's movement skill's `GetSkillEffect` if present, or defaults to vanilla movement skill's `GetSkillEffect` if the pawn has no move skill or does not replace `GetSkillEffect`. Using this function allows either calling the pawn's default logic without change, or appending an effect to an existing skill.

### Example - Add splash animation
A simple example of appending a skill effect action is a move skill that adds a splash animation after moving.
```lua
function CustomSkill:GetSkillEffect(p1, p2)
  local ret = SkillEffect()
  ret:AddMove(Board:GetPath(p1, p2, Pawn:GetPathProf()), FULL_DELAY)
  local damage = SpaceDamage(p2, 0)
  damage.sAnimation = "Splash"
  ret:AddDamage(damage)
  return ret
end
```
To take the pawn's move skill into account, it would be written as follows:
```lua
function CustomSkill:GetSkillEffect(p1, p2)
  local ret = pawnMove.GetSkillEffect(p1, p2)
  local damage = SpaceDamage(p2, 0)
  damage.sAnimation = "Splash"
  ret:AddDamage(damage)
  return ret
end
```

### Example - Teleport to 0,0

A more complicated example finishes our teleport skill from above. In that example, your teleport' `GetSkillEffect` may be written as follows:
```lua
function CustomSkill:GetSkillEffect(p1, p2)
  local ret = SkillEffect()
  local reachable = Board:GetReachable(p1, Pawn:GetMoveSpeed(), Pawn:GetPathProf())
  if list_contains(extract_table(reachable), p2) then
    ret:AddMove(Board:GetPath(p1, p2, Pawn:GetPathProf()), FULL_DELAY)
  else
    ret:AddTeleport(p1, p2, FULL_DELAY)
  end
  return ret
end
```
To take the mech's move skill into account, the code can be changed to the following:
```lua
function CustomSkill:GetSkillEffect(p1, p2)
  local reachable = pawnMove.GetTargetArea(p1)
  if list_contains(extract_table(reachable), p2) then
    return pawnMove.GetSkillEffect(p1, p2)
  else
    local ret = SkillEffect()
    ret:AddTeleport(p1, p2, FULL_DELAY)
    return ret
  end
end
```

## Real examples

Some examples usages of this library exist in [tosx's Cauldron Pilots](https://subsetgames.com/forum/viewtopic.php?f=25&t=34325) in the file.
* Janet Walker's `VanishSkill`: Mech can teleport similarly to the example.
* Marika Prochazka's `MaraSkill`: runs some logic to keep track of when the custom skill was used before running vanilla logic.
* Karl Schraeder's `CyherSkills`: neutralizes negative terrain after movement

Download that mod and check the file `Scripts/skills.lua` for examples.