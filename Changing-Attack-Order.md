Attack order in Into the Breach is simply determined by the the team then by order of the pawns in the save file, which also corresponds to the order the pawns were added to the board. This means attack order can be manipulated by removing a pawns from the board and adding them back in a different order.

## Team attack order

Enemy pawns (vek, enemy bots) always attack before neutral pawns (train, earth mover, mine-layer bots)

## Making a pawn attack last

To make a pawn attack last, you simply need to remove it from the board and immediately readd it. To make it happen as a weapon result, the logic can be added in a script.

The following code is an example of making an enemy attack last:
```lua
-- SkillEffect ret
-- Point point
local function makeAttackLast(ret, point)
  ret:AddScript(string.format([[
      local point = %s
      local pawn = Board:GetPawn(point)
      Board:RemovePawn(pawn)
      Board:AddPawn(pawn, point)
    ]], point:GetString()))
  return ret
end
```

Since this will not show anything in the weapon preview, it is encouraged you add a custom icon to display on the targeted space as well.

## Making a pawn attack first

While it is easy to make a pawn attack last, there is no easy way to make a pawn attack first. Instead, one method is removing every hostile pawn you wish the desired pawn to attack before from the board then adding the pawns back in their original order. This can be by iterating the list from `extract_table(Board:GetPawns(TEAM_ENEMY))`, which should return pawns in the order they were added to the board.