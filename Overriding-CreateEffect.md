Overriding the vanilla `CreateEffect()` function appears to be useful for modifying shop loot, time pod bonuses, and perfect island bonuses. However, it has a few challenges which are described on this page.

## Limited data

Only the keys `cores`, `money`, `pilot`, `power`, `stock`, and `weapon` are saved to the save file, any other data is discarded.

## Many usages

`CreateEffect()` is widely used throughout the game for many different rewards. The table below describes all the places it is seen in the game, and how to distinguish between different effects.

| Name | Properties | Notes  |
|:-----|:-----------|:-------|
| Time Pod    | `cores` and either `pilot`, `weapon`, or neither | Unique from shops as `money` is unset. `stock` also works for pilots or cores, or the fact that both are set. |
| Strange Pod | `cores` and `pilot` | `pilot` is one of `Pilot_Mantis`, `Pilot_Rock`, or `Pilot_Zoltan` |
| Shop Weapon | `money`, `weapon` | `stock` is unset, defaulting it to 1 |
| Shop Power  | `money`, `power`, and `stock` | `stock` is `-1`, making it unlimited |
| Shop Cores  | `cores`, `money`, and `stock` | `stock` is `-1`, making it unlimited |
| Perfect Island Weapon | `weapon` | Distinguishable as stores set `money` and pods set `cores` |
| Perfect Island Pilot | `pilot` | Distinguishable as stores set `money`/`stock` and pods set `cores` |
| Perfect Island Power | `power` | Distinguishable as stores set `money` and `stock` |

Credit to Lemonymous for some of the information that was documented in his `bonusStore` library.

## Determinism and idempotence

Any override from `CreateEffect()` has the possibility of running multiple times, passing in either the data from the last time you ran it or the original data. This means that if you have a random removal, you need to keep track of the original effect to ensure your list does not rapidly empty. This also means that for random changes, you need to set some sort of marker in the effect to prevent from running your randomization at every game reload (meaning the user can rerandomize by leaving and reentering the game).

As mentioned above, only certain keys are saved. One key that works well as a marker is `stock` as in all cases except the store, `stock` does not matter. Any negative value is treated as unlimited, any positive as limited. Any other key will have an effect on the player when the instance is used.

## Reloading in memory

Changes made in `CreateEffect()` do not immediately apply. Instead, they will apply the next time the game reloads the save file. This is done either when the player hits "Reset Turn" or when they exit a game and reload from the main menu at a later time.

Fortunately, most instances of `CreateEffect` are created at the start of the island, including time pods, perfect island bonuses, and the shop, and very few players complete an island without a single "Reset Turn".

One problematic exception is Strange Pods, as the effect instance is not created until the beacon appears in a mission. As a result, if the player never leaves the game during the mission nor uses "Reset Turn", your changes will never appear.