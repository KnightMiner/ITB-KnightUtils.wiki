The Save Data library adds helper functions to easily parse save data. This will make it easy to read pawn data, board data, and other generic data. If you have a common type of data that is not provided here, let me know and I can add it.

## Importing

To use this library in a mod, download the [latest version](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua) and paste it in `<your mod>/scripts/libs`.

The library can be loaded using the following two lines:
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local saveData = require(path .. "libs/saveData")
```

## Basic data

For most data in the save file, all you want is safety checks to make sure the data is where you expect it to be, which this function handles

### [`saveData.safeGet(data, ...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua#L13-L19)

This function safely gets a piece of data from within a nested table. The first parameter, `data`, is typically your save game object. The `...` allows any number of parameters for keys to fetch within that table. If the value at any key is `nil`, the function will return `nil`.

#### Example - Palette ID

The following code gets the color of a mech from save data based on it's pawn ID. This data is located in `GameData.current.colors[pawnIndex]`.

```lua
local color = saveData.safeGet(GameData, "current", "colors", Pawn:GetId()+1)
```

### [`saveData.pountIndex(point, width)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua#L30-L35)

This function will index a point to make it a valid table key. It is likely provided to you as part of `modApiExt` under the name of `p2idx`, but in case you want something independent of that library, this is available. It is used internally by this library as well.

### [`saveData.dataUnavailable()`](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua#L41-L44)

This function simply returns a boolean if the save data is unavailable. Assuming you are calling this library within skills, there are only two cases where pawn and space data are unavailable:
* Within the mech tester
* Within tooltip images

Most other save data is available at any point once the game start. If you need pawn or space data, use this in order to add a fallback for tip images and the mech tester.

## Pawns

Pawn data gives you information about certain pawns on the board based on their unique ID. As mentioned above, pawn data is not available within the mech tester or tooltip images. In other contexts, it can be fetched using the following functions.

### [`saveData.getPawnKey(id, ...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua#L99-L106)

This gets a key from the save data for the given pawn ID. The parameter `id` can take either a `Pawn` instance, or an integer ID. `...` again refers to the keys that must be used to get to the desired data.

#### Example - Max Health

The following code gets the maximum health for a pawn, falling back to the default health if unavailable:

```lua
local function getPawnMaxHealth(pawn)
  -- if no region, use base health, won't consider pilot and other upgrades but better than nothing
  if saveData.dataUnavailable() then
    return _G[pawn:GetType()]:GetHealth()
  end
  return saveData.getPawnKey(pawn, "max_health")
end
```

### [`saveData.getAllPawns(...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua#L117-L123)

Due to the way save data is structured, it is a lot more efficient to fetch data for all pawns if you know you will need to check multiple pawns. This function gets data at the given key(s) for all pawns on the board, returning a table of pawn IDs to the intended data. This allows you to get data for a single pawn by indexing it with their pawn ID.

#### Example: Pawn Owners

The following code iterates through a list of `BoardPawns` and checks the owner for multiple pawns:
```lua
local owners = saveData.safeGet(GameData, "current", "colors", Pawn:GetId()+1)
for _, pawn in ipairs(someListOfPawns) do
  local owner = owners[pawn:GetId()] -- note it may be nil if no owner
  if owner == Pawn:GetId() then
    -- do stuff with pawns owner
  end
end
```

## Spaces

Space data gives you information about the state of the board. As mentioned above, space data is not available within the mech tester or tooltip images. In other contexts, it can be fetched using the following functions.

### [`saveData.getSpaceKey(space, ...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua#L149-L156)

Gets a key of save data for the space `space`. As with most other functions, accepts any number of arguments for keys after the space.

#### Example - Getting Items on the Board

The following code checks the point 1,1 to get any items present:

```lua
local item = saveData.getSpaceKey(Point(1,1), "item")
if item ~= nil then
  -- do stuff with the item
end
```

### [`saveData.getAllSpaces(...)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/saveData.lua#L179-L185)

As with pawns, it is more efficient to get data for all spaces if you plan to look up multiple spaces. This function returns a map of points to the desired data. Note that while normally points do not work well as table keys, this library does some magic to make them work.

#### Example - Get Shielded Tiles

The following code gets a list of all tiles with shields, allowing you to prevent adding a shield to a tile twice:

```lua
local isShielded = saveData.getAllSpaces("shield")
for _, point in ipairs(someListOfPoints) do
  if not isShielded[point] then
    -- do something with tiles that are not shielded
  end
end
```