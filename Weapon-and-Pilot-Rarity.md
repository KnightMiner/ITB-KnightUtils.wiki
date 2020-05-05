Both weapons and pilots in Into the Breach support a rarity key which can be used to configure how often the pilot or weapon shows up in time pods, perfect island rewards, and the store.

## Drop behavior

When generating a drop, the game will first randomly choose a rarity class. Once a class is chosen, there is an equal chance of choosing any drop from that class that has not already been chosen in this run.

If all weapons or pilots are chosen, the list is reshuffled so duplicates may start to appear.

## Rarity classes

There are five usable rarity classes. Any rarity that is not in these classes will behave the same as class 0.

| Class | Behavior |
|:------|:---------|
| 0 | Does not drop ever. Typically rarity of 0 will never get added into the list in the first place |
| 1 | 40% chance for the class to be chosen |
| 2 | 30% chance for the class to be chosen |
| 3 | 20% chance for the class to be chosen |
| 4 | 10% chance for the class to be chosen |

## Defaults and setting rarity

### Pilots
To set a pilot's rarity, simply set `Rarity` in the pilot object. Note that all vanilla pilots have either a rarity class of 0 or 1, meaning setting a rarity of 2-4 may cause the pilot to appear more common. For example, setting a rarity of 4 will change the chance from 1 in `<number of pilots>` to a 20% chance of getting your pilot and a 80% of getting any other pilot.

To make a pilot never drop, but still be added to the mod loader list, one option is to set `Rarity` to 1 during `CreatePilot`, then set the rarity to 0 immediately after the call. However, note this will cause crashes if every pilot is encountered in a single run as rarity 0 pilots block reshuffling.

### Weapons

Weapons override `GetRarity` to calculate based on the weapon cost. The behavior will make the rarity of all weapons equal to the power cost plus 1, meaning a 2 core weapon will have a rarity of 3. The minimum rarity changes based on the island:
* Island 1 has no minimum. However, no weapon costs less than 1 core, so the minimum is effectively 1.
* Island 2 has a minimum of 2, so 0 and 1 core weapons will have the same rarity on this island.
* Islands 3 and 4 have a minimum rarity of 1.

Overall, this means any weapon costing 4 or more cores will never drop by default, acting the same as a rarity of 0.

To manually set a rarity, it is necessary to override `GetRarity` to return your new value. Note that no matter what value you set, if the weapons's class does not match any in the current squad (based on `Game:IsMechClass`), it will have a rarity of 4. For reference, a class of `""`, meaning any class, always matches.