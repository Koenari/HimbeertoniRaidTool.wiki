# Loot Distribution
This is to shine some light on the inner workings of how loot is distributed.
### How it works
Players are considered for Need if the corresponding slot does not have either their BiS item or an item at an iLvl >= the current item.
All players ciónsidered for need are sorted by the rules selected ([see below](#rules)). Results of the computations are shown like [this](#loot-results).
#### Loot Session
![Loot Session](https://raw.githubusercontent.com/Koenari/HimbeertoniRaidTool/master/OtherResources/Promotion/Loot%20Session.png)
#### Loot Results
![Loot Results](https://raw.githubusercontent.com/Koenari/HimbeertoniRaidTool/master/OtherResources/Promotion/Loot%20Results.png)
### Rules
| Rule | Description |
|-----|-----------------|
| _BiS > Upgrade_ | Simply prefers players if the item is their BiS over people that have a different BiS |
| _Role priority_ | Prefers players by role (the order is configured globally in configuration or per raid group) |
| _Highest item level gain_ | Prefers player that gains most item level from the item in consideration |
| _Lowest overall item level_ | Prefers the player with the smallest average item level |
| _DPS_ | Simply sorts by highest dps (You need to manually curate a dps value per player for this to work) |
| _Rolling_ | Uses a rolled number (0-100) to decide (Rolls are done per item) |
