Both weapons and pilots in Into the Breach support a rarity key which can be used to configure how often the pilot or weapon shows up in time pods, perfect island rewards, and the store.

## Rarities

There are five usable rarities. Any rarity that is not in these this list will behave the same as rarity 0.

| Rarity | Behavior |
|:-------|:---------|
| 0 | Does not drop ever. Typically rarity of 0 will never get added into the list in the first place |
| 1 | 40% chance for the rarity to be chosen |
| 2 | 30% chance for the rarity to be chosen |
| 3 | 20% chance for the rarity to be chosen |
| 4 | 10% chance for the rarity to be chosen |

When generating a drop, the game will first randomly choose a rarity. Once a rarity is chosen, there is an equal chance of any drop matching that rarity to be dropped, as long as that drop that has not already been chosen in this run. If nothing matches the rarity, a new rarity is generated.

If all weapons or pilots are chosen, the list is reshuffled so duplicates may start to appear.


## Defaults and setting rarity

### Pilots
To set a pilot's rarity, simply set `Rarity` in the pilot object. Note that all vanilla pilots have either a rarity class of 0 or 1, meaning setting a rarity of 2-4 may cause the pilot to appear more common. For example, setting a rarity of 4 will change the chance from 1 in `<number of pilots>` to a 20% chance of getting your pilot and a 80% of getting any other pilot.

To make a pilot never drop, but still be added to the mod loader list, one option is to set `Rarity` to 1 during `CreatePilot`, then set the rarity to 0 immediately after the call. However, note this will cause crashes if every pilot is encountered in a single run as rarity 0 pilots block reshuffling.

### Weapons

Weapons override `GetRarity` to calculate based on the weapon cost. The behavior will make the rarity of all weapons equal to the power cost plus 1, meaning a 2 core weapon will have a rarity of 3. The minimum rarity changes based on the island:
* Island 1 has no maximum. However, any weapon costing 4 or more cores will never appear as its rarity will be invalid.
* Island 2 has a maximum of 2, so weapons costing 1 or more cores are just as common.
* Islands 3 and 4 have a maximum rarity of 1, so all weapons are just as likely.

Note that no matter what is returned from `GetRarity`, if the weapons's class does not match any in the current squad (based on `Game:IsMechClass`), it will have a rarity of 4. For reference, a class of `""`, meaning any class, always matches.

To manually set a rarity, it is necessary to override `GetRarity` to return your new value. Lemonymous's [shop library](https://github.com/Lemonymous/ITB-modding-libraries/blob/master/libs/shop.lua) will automatically override for you, allowing you to set a rarity using `lmn_CustomRarity`. Just note that setting the rarity to 2 or 3 may cause the weapon to be too common after the first island.