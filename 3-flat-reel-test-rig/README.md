# 3. Flat reel test rig

A single-finger bench rig, not a wearable part. The reel lies flat to save height, and a servo pulls a band round the spool to stop the string.

> **The brake doesn't work as drawn.** On the first print the band loosened when the finger closed and tightened when it opened. Useful for the reel and sensor layout, not as a finished brake.

![CAD](images/cad-overview.png)

## Files
[stl/flat_reel_print_bed.3mf](stl/flat_reel_print_bed.3mf): all the parts laid out for one PETG print. Colours in the picture: grey base, blue spool, orange brake band, green sensor bridge.

## Buy
| Part | Qty | Notes |
|---|---|---|
| SG90 servo | 1 | Pulls the band |
| Badge reel spring | 1 | Pocket is 30.8 mm across, 7.3 mm deep |
| 2.4 mm steel rod | about 55 mm | One 22 mm axle and pins of about 15 mm |
| Diametric magnet, 2 x 4 mm | 1 | On the spool axis |
| SS49E hall sensor | 2 | 90 degrees apart, in the bridge |
| Drink can strip | 1 | Low friction shim for the band |
| m1.4 self-tapping screws | a few | |

## Assembly (draft)
1. Ream the spool bore until it turns freely on the rod. It is drawn at 2.6 mm and came out tight; about 2.8 mm works better.
2. Press the axle and pins into the base.
3. Put the badge reel spring in the base pocket. **It is under tension, so let it out slowly.**
4. Glue the magnet on the spool axis, tie on the string, then fit the spool and hook up the spring.
5. Line the band with the drink can strip, fit it round the spool and pin its fixed end.
6. Screw in the servo and link it to the free end of the band.
7. Put the sensors in the bridge and screw it over the spool.

## What it taught
- A band brake only grips hard in one direction, so the anchor has to go on the correct end.
- A brake that holds the spool can't tell when the finger starts to open. [Glove v2](../4-glove-v2-concept/) adds a one-way ratchet for that.
- Rough overhangs made the band bind, so its height went from 5.6 to 5.0 mm.
