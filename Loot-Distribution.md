# Loot Distribution
This is to shine some light on the inner workings of how loot is distributed.
### Need or Greed
Players are considered for Need if the corresponding slot does not have either their BiS item or the currently distributed item.<br>
This is done in such a manor to facilitate possible scenarios where even a reduction in item level could bbe beneficial due to beter stats.

### Rules used
* _BiS > Upgrade_: Simply prefers players if the item is their BiS over people that have a different BiS
* _DPS > Tank > Heal_: Prefers players by role (for details see section below)
* _Highest item Level gain_: Prefers player that gains most item level from the item in consideration
* _Lowest overall item level_: Prefers the player with the smallest average item level
* _Rolling_: Uses a rolled number (0-100) to decide (higher roll wins)

### DPS > Tank > Heal
If you use strict ruling:<br>
Melee > Caster > Physical Ranged > Tank > Healer

without strict ruling<br>
Melee > Caster = Physical Ranged > Tank > Healer