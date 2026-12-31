# 2. Vertical reel glove

**The last glove tested.** Each finger has a spring reel standing upright on the back of the hand. A string runs from the reel, through a guide that swings sideways with the finger, to the fingertip. Rework of the LucidGloves Prototype 4 / 4.1 reel, with hall sensors in place of the potentiometer.

![Reel and splay guide in CAD](images/reel-cad.png)
![Printed parts](images/printed-parts.png)
![Hand plate in CAD](images/hand-plate-cad.png)

## Files
- [stl](stl/): one of each part, in the orientation they sit on the hand. **Rotate them flat before printing.**
- [cad/VerticalReelGlove.step](cad/VerticalReelGlove.step): everything, including the older v5 hand plate, the thumb carrier, the dev board plate, fit coupons and a jig for bending the sensor legs.

## Print
| Part | Per hand | Material | Notes |
|---|---|---|---|
| Tensioner_v5 | 5 | PETG | Reel body, holds the two curl sensors |
| HapticSpool | 5 | PETG | |
| SpoolCover_open | 5 | PETG | |
| Spring_Lid_v5 | 5 | PETG | Holds the spring |
| Pivot_hanging, Bearing_Holder_hanging, Splay_cover | 5 each | PETG | The splay guide |
| Finger_carrier_2 | 5 | PETG | Same part for fingers and thumb |
| TPU_plate_v6 | 1 | TPU | 1.2 mm thick, 109 x 142 mm |
| Tracker_plate | 1 | PETG | 45 degree flange for a tracker |

Print a hall pocket fit coupon from the STEP file first. The pockets are tight.

## Buy
| Part | Per hand | Notes |
|---|---|---|
| Retractable badge reel | 5 | Use the spring, and the steel insert as a low friction string guide |
| SS49E / OH49E hall sensor | 15 | Two for curl, one for splay, per finger |
| Diametric magnet for the spool | 5 | Size **not recorded** |
| Splay magnet | 5 | Size **not recorded** |
| 6700 bearing (10 x 15 mm) | 5 | Splay pivot |
| Finger boards, upper and lower | 5 each | See [shared](../shared/) |
| m1.4 self-tapping screws | a bag | 1.4 mm pilots, 1.6 mm clearance, 4.2 mm head recess |
| Flat hair-tie elastic, 5 x 2 mm | | Knotted into the round cups on the plates |
| 25 mm strap | 1 | Through the slots in the TPU plate |
| 1/4"-20 tripod screw | 1 | Holds the tracker |
| Strong thin string | | Type **not recorded** |

Plus the controller parts in [shared](../shared/).

## Assembly (draft)
**Reel, five times**
1. Bend the sensor legs and push the two curl sensors into the L-shaped pockets in the middle of the tensioner.
2. Glue the magnet into the spool's centre, facing the sensors.
3. Move the badge reel spring into the spring lid. **It is wound under tension: wear eye protection and let it out slowly.**
4. Tie the string to the spool and wind it on. Fit spool, cover and lid, joining the spring to the spool with a turn or so of tension.
5. Screw the three layers together through the side tabs. Pull the string: it should come out smoothly and wind all the way back.

**Splay guide, five times**

6. Press the steel insert into the front of the pivot, and the magnet into its top pocket.
7. Press the bearing into the holder and the pivot through the bearing. It hangs underneath.
8. Put the splay sensor in the cover and screw the cover on. Leave a small gap so nothing rubs.
9. Thread the string through the pivot. The channel is open from below.

**Hand**

10. Slide each reel onto the dovetail block of a finger carrier and fit its splay guide.
11. Screw the carriers to the TPU plate from below, so the heads sit in the recesses.
12. Add the tracker plate, controller, strap and elastics.
13. Solder the boards, wire up and calibrate, see [shared](../shared/).

## Known problems
- Closing a finger also moves its splay reading a little. The guide shape needs rework.
- The reels stand about 35 mm tall, which is why the flat reel exists.
- Tie the string to a ring or cap that can't slip. The spring pulls on it all the time.
