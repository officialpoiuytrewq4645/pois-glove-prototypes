# 1b. Hinged finger rack

Racks for [PoiMod](../) made of links that fold with the finger, so the rack doesn't stick out past the fingertip when you make a fist.

![Links](images/printed-parts.png)
![In CAD](images/cad-overview.png)

## Files
| Folder | What |
|---|---|
| [stl/gap-0.6mm-extra-clearance](stl/gap-0.6mm-extra-clearance/) | 0.6 mm gap for the spring, plus 0.15 mm more clearance round the hinge. Adds `LinkSocket2` |
| [stl/gap-0.6mm](stl/gap-0.6mm/) | Same without the extra clearance |
| [stl/one-piece-45deg](stl/one-piece-45deg/) | Whole rack in one file, with 45 degree slopes so it prints without supports |
| [cad/HingedFingerRack.step](cad/HingedFingerRack.step) | CAD, April 2026. Later changes are not in it |

## Buy
| Part | Notes |
|---|---|
| Hinge pins | Holes are 1.5 mm in the CAD. Use 1.5 mm wire or rod, or drill to fit |
| Spring for the 0.6 mm gap | Type and size **not recorded** |

## Assembly (draft)
1. Print one hinge pair first (`LinkPlug` and `LinkSocket`) to pick the clearance version that suits your printer.
2. `RackPlug` is the toothed end that goes through the module. `EndLink` is the fingertip end.
3. Slide each plug into a socket. The row of holes sets the length: line the hinges up with your finger joints, then pin it.
4. Fit the spring in the gap, then the hinge pins. Every joint should fold freely.
5. Use it in place of `FingerRackz` in the PoiMod steps.
