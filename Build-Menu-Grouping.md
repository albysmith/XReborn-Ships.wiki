
- Each group defined in the ship component file appears as a separate tab in the buy screen, but the tab number does not correspond to the group name
- If a shield is not included in a group at all, it will appear in the shield section; each individual ungrouped shield will have a separate tab
- If a shield is part of a group that only has other shields in it, it will appear in the turrets section
- Ships without shield category will allow hits to their hull before their shields are down
- Shields included in engine/weapon/turret groups protect those items and must be destroyed before the other items in the group
- An empty string in the group field is the same thing as having no group at all
- All engines should be in the same group; multiple groups are possible, but the last selected type applies to all engines, regardless of group
### Grouping Rules
||Shield|Engine|Turret|
|---|---|---|---|
|Shield   | yes  | yes  |  yes  |
|Engine   |  yes |  yes |  no   |
|Turret   |   yes| no   | yes   |
##### * Do not mix turret, engine, or shield sizes
