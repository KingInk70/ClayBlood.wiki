This page details each section of the _Weapon Information_ tab, and explains how to interpret it.

## Upgrade Coefficient
These values determine how various aspects of the weapon improve upon upgrading it.\
\
Format: `a (+ b) | c`\
 `a`: The percentage by which this stat will change upon upgrade. \
 `b`: The value that will be added to `a` upon upgrade. \
 `c`: The `a` value that will apply next upgrade, as determined by the formula `a + (b * current upgrade level)` \
\
Example: 
> Physical Damage Upgrade Coefficient: `110 (+ 2) | 116`

Translation:
> The physical damage of this weapon will multiply by 1.16 next time it is upgraded.