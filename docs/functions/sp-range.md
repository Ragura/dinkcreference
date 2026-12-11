# sp_range

**Version:** <VersionInfo dink="" standalone />&nbsp;<VersionInfo freedink="" standalone />&nbsp;<VersionInfo dinkhd="" standalone />&nbsp;<VersionInfo yedink="" standalone />

<Prototype>int sp_range(int active_sprite, int range[-1])</Prototype>

`sp_range()` gets or sets the `range` value for the `active_sprite`.

For an `active_sprite` that is playing an animation sequence with a special damage frame (i.e. attack sequences), the `range` value is used to temporarily deform the hardbox of all other sprites according to the current direction of the `active_sprite`. The `active_sprite` will hit any of the `active_sprites` that it overlaps.

| Direction | Left | Top | Right | Bottom |
|--|--|--|--|--|
| 2 | -15 - (range / 8) | -5 - (range * 7 / 6) | 15 + (range / 8) | 10 |
| 4 | -5 | -15 - (range / 8) | 5 + range | 20 + (range / 8) |
| 6 | -5 - range | -15 - (range / 8) | 5 | 20 + (range / 8) |
| 8 | -15 | -5 | 15 | 10 + (range * 7 / 6) |

For range 0(default):
| Direction | Left | Top | Right | Bottom |
|--|--|--|--|--|
| 2 | -15 | -41 | 15 | 10 |
| 4 | -5 | -15 | 33 | 20 |
| 6 | -33 | -15 | 5 | 20 |
| 8 | -15 | -5 | 15 | 46 |

So, the `range` value essentially extends the hardboxes so that they're easier to hit based on the `active_sprite's` current direction. If the `active_sprite` is facing right and attacks, the hardboxes of all sprites are temporarily extended left range pixels (among other changes).

For [sp_brain()](./sp-brain.md) 11 and 17 (missiles), range pixels are added around the missile's hardbox to make it more likely to hit enemies.

It is possible to see `sp_range` deformed hardboxes in debug mode.
