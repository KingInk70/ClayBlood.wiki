This page details each section of the _Weapon Information_ tab, and explains how to interpret it.

## Scaling
This section describes how different _Facets_ affect the weapon's damage.\
\
Format:
```
Facet     | Impact | [Damage type 1]
[Facet 1] | a (b)  | c (d)
```
`a`: The impact multiplier of this facet, that determines how much the facet increases the weapon's damage.\
`b`: The impact value of this facet, which is `a` percent of the facet's level.\
`c`: The portion of the impact value that applies to this damage type (on a scale of 0 - 1)\
`d`: The bonus to this damage type provided by this facet, as determined by the formula `b * c`

Example:
> ```
> Facet     | Impact   | Physical | Fire
> Strength  | 50 (10)  | 0.8 (8)  | 0.2 (2)
Translation:
> This weapon will deal half the value of its bearer's _Strength_ as additional damage, which split 80/20 between physical and fire damage.\
> The current bearer has 20 Strength, which converts to a bonus 8 physical and 2 fire damage.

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