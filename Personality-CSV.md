This Personality CSV library handles loading in pilot personality dialog from a CSV file in the same format used in Into the Breach 1.1. This is supported by modloader version 2.5.2 or later.

## Importing

To use this library in a mod, download the [latest version](/KnightMiner/ITB-KnightUtils/blob/master/libs/personalityCSV.lua) and paste it in `<your mod>/scripts/libs`.

The library can be loaded using the following two line from within your init function
```lua
local personality = require(self.scriptPath .. "libs/personalityCSV")
```
Or within another script, use the following two lines:
```lua
local path = mod_loader.mods[modApi.currentMod].scriptPath
local personality = require(path .. "libs/personalityCSV")
```

## Loading personalities

To load in a personality, first place your personality CSV file anywhere in your mod folder. I recommend making a new directory `personalities` on the same level as `scripts`, so your folder structure is as follows:
* Mod
  * `scripts`
    * `init.lua`
  * `personalities`
    * `pilots.csv`

### [`personality.load(path, start)`](/KnightMiner/ITB-KnightUtils/blob/master/libs/personalityCSV.lua#L75-L81)

This function will load in a personality CSV file from `path`. 
* `path` is the path to your CSV file, excluding the extension.
  * It is relative to your mod root directory, so with the above example, use `"personalities/pilots.csv"`.
  * If you place your CSV file within your script's folder, make sure to append `scripts`, for example `"scripts/personalities/pilots.csv"`.
* `start` is the first row of dialogue in your file
  * In vanilla's `pilot.csv`, the first row is 8. Vanilla's `missions.csv` starts at 3
  * It is recommended to use at least 5 for pilots, as two features (parents and display names) do not work otherwise.

## CSV format

Personality CSV files follow a specific format.

### Rows

* The first row contains the personality's debug name. This will show in error messages for missing dialogues.
* The second row contains the personality's ID. This will match the value passed into your pilot.
* The third row contains the personality's parent
  * Any dialogue you do not provide will be pulled from the parent.
  * If left as an empty string, your pilot will have no parent.
  * If `start` is 3, this will be skipped, like setting parent to an empty string.
* The fourth row contains the personality's name.
  * This value is typically the same as the first row. Leave blank for recruits who generate their names.
  * If `start` is 4 or less, the personality's debug name will be used for this instead.

### Columns

* The first column is used by vanilla for categories, which are ignored
* The second column contains the event names for the dialogue.
* Each later column is a personality, though it will be ignored if the second row is blank. Vanilla does this to make a notes column.

### Cells

Each dialogue cell contains text wrapped in quotation marks. You can optionally provide more than one text by separating each set between quotation marks with a comma.
