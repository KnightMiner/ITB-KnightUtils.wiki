## [`pawnMove.GetDefaultTargetArea(p1, move)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L53-L59)

This function is a convenient way to get the default logic for `Move:GetTargetArea` as the original is not safe to call (can lead to stack overflows). It includes the extended move parameter to set the move speed.

## [`pawnMove.GetDefaultTargetArea(p1, move)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L64-L71)

This function is a convenient way to get the default logic for `Move:GetSkillEffect` as the original is not safe to call (can lead to stack overflows). It handles regular, leaping, and teleporting movement based on the pawn type, and includes the extended `ret` parameter to build on an existing `SkillEffect`

## [`pawnMove.OverridesTargetArea()`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L134-L138)

This function is a simple check to determine if a pawn has a custom move skill that overrides `GetTargetArea`. It can be used to disable a pilot move skill if that would break compatibility, though generally you should provide an alternative (see below)

## [`pawnMove.OverridesSkillEffect()`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L143-L147)

Similarly to `pawnMove.OverridesTargetArea`, this function checks if a pawn has a custom move skill that overrides `GetSkillEffect`. It can be used to disable a pilot move skill if that would break compatibility, though generally you should provide an alternative (see below).

## [`pawnMove.HasFunction(name)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L123-L128)

This function is used to check if a pawn has a move skill with a custom function. This be used alongside `pawnMove.OverridesTargetArea` or `pawnMove.OverridesSkillEffect` to check if the mod added special compatibility for your pilot mod.

### Example - Checking for a custom target area function

Suppose your move skill relies heavily on the fact that vanilla pawns move in taxicab distance. You can add the following check to the top of your `GetTargetArea` to cancel if its overridden:

```lua
function CustomSkill:GetTargetArea(p1)
  if pawnMove.OverridesTargetArea() then
    return pawnMove.GetTargetArea(p1)
  end

  -- run super custom logic
  return ret
end
```

However, this essentially prevents any compatibility to be added in the future. Using `pawnMove.HasFunction` allows better compatibility:

```lua
function CustomSkill:GetTargetArea(p1)
  if pawnMove.OverridesTargetArea() and not pawnMove.HasFunction("CustomTargetArea") then
    return pawnMove.GetTargetArea(p1)
  end

  -- run super custom logic
  return ret
end
```

Note that in a real example, you would name the custom function something unique to your mod.

## [`pawnMove.CallFunction(name, default, ...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/pawnMoveSkill.lua#L170-L177)

This function is an easy way to call a custom move skill function if present, or to call your own logic if that custom function is missing. `name` is expected to be something unique to your mod, a good way to make it unique is including the pilot's name. `default` can be either a function or a normal value if the custom function simply returns a value. Any number of parameters can be passed after the default function and they will be passed into either the pawn's compatibility function if present, or your default function.

### Example: Custom target space

Suppose your pilot allows teleporting to 0,0 like in the basic skill example. However, you want custom pawns to be able to choose their own teleport point. The following logic would accomplish this:
```lua
function CustomSkill:GetTargetArea(p1)
  local ret = pawnMove.GetTargetArea(p1)
  local extra = pawnMove.CallFunction("TeleportTargetSpace", Point(0,0))
  if not list_contains(extract_table(ret), extra) then
    ret:push_back(extra)
  end
  return ret
end
```

### Example: Allow leaping in a straight line

Suppose your pilot allows the mech to leap to any space up that is reachable by flying. This could easily be coded as a basic skill, however what if the pawn gets double move speed from upgrades, or half, or only moves diagonally? To solve this, you can give the mech a function to return what spaces they think they should move to, and provide default logic if they do not change `GetTargetArea`:
```lua
local function defaultTargetArea(p1)
  local ret = pawnMove.GetDefaultTargetArea(p1)
  local defaultSpaces = extract_table(ret)
  for i = 1, Pawn:GetMoveSpeed() do
    local point = p1 + DIR_UP*i
    if not Board:IsValid(point) then break end
    if not Board:IsBlocked(point, Pawn:GetPathProf()) and not list_contains(defaultSpaces, point) then
      ret:push_back(point)
    end
  end
  return ret
end

function CustomSkill:GetTargetArea(p1)
  -- skip if they replace GetTargetArea but do not provide a custom target area
  if pawnMove.OverridesTargetArea() and not pawnMove.HasFunction("LeapUpTargetArea") then
    return pawnMove.GetTargetArea(p1)
  end
  -- call custom function if defined, or ours if no custom function
  return pawnMove.CallFunction("LeapUpTargetArea", defaultTargetArea, p1)
end
```

## Real examples

Some examples usages of this library exist in [tosx's Cauldron Pilots](https://subsetgames.com/forum/viewtopic.php?f=25&t=34325):
* Kate Shreeve's `CricketSkill`: Mech can leap in a straight line based on the pawns move speed.

Download that mod and check the file `Scripts/skills.lua` for examples.

## [List of custom functions](Pawn-Move-Skill-|-List-of-Custom-Functions)

Please see the page linked in the header to see a list of custom move skill functions added by mods. If your need is the same as or similar to another pilot mod, consider collaborating with them and using the same custom function for both of your needs.

If your mod adds a custom move skill function, please send (KnightMiner) me a message on Discord or the subset games forums and I will add it to the list.