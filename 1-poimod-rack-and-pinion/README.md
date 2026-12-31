# 1. PoiMod (rack and pinion)

A rework of the LucidGloves Prototype 5 finger module. The finger pushes a rack through the module, the rack turns the magnet pinion, and two hall sensors read the magnet's angle. The whole module pivots on a bearing to follow side-to-side movement (splay).

![Assembly in CAD](images/cad-overview.png)
![Printed parts, v1.0](images/printed-parts.png)

## Files
| Folder | What |
|---|---|
| [stl/v1.0](stl/v1.0/) | Newest set of STLs. Start here |
| [stl/v0.2](stl/v0.2/), [stl/v0.1](stl/v0.1/) | Older sets. v0.2 has the only `GlovePlate` (hand plate) STL |
| [stl/rings](stl/rings/) | Prototype 5 guide and end rings, unchanged from LucidGloves |
| [cad/PoiMod.step](cad/PoiMod.step) | Whole assembly. **Newer than the STLs**, so some parts differ |
| [hinged-rack](hinged-rack/) | Folding racks that replace `FingerRackz` |

## Print
| Part | Per finger | Notes |
|---|---|---|
| SensorHousing | 1 | `SensorHousing_with_slider` instead if using RackSlidingSurface |
| RackSlidingSurface | 1 | Use a different material from the finger rack |
| SensorHousingBaseplate, SensorTop, BearingRetainer | 1 each | |
| MagnetPinion | 1 | Print alongside other parts, or lower the minimum speed |
| FingerRackz | 1 | Or a hinged rack |
| ServoRack | 1 | Force feedback only. Print alongside other parts or it comes out weak |
| StepperPinion | 1 | Experiment, optional |
| GlovePlate (v0.2) | 1 per hand | 151 x 93 mm |
| FingerRings | 1 set per hand | 4 sizes in one file |

Slicer settings used: PETG, 0.2 mm layers, 3 walls, 15% infill. `slicer-modifiers` holds the shapes used in the slicer to control supports in the housing.

## Buy
| Part | Per finger | Notes |
|---|---|---|
| SS49E / OH49E hall sensor | 3 | Two for curl, one for splay |
| Bearing, 15 mm outside | 1 | Splay pivot. Check the bore and width against the CAD |
| Curl magnet | 1 | Size **not recorded**. Stock Prototype 5 uses a diametric magnet; one test glove used 5 small cylinders end to end |
| Splay magnet | 1 | Size **not recorded** |
| M3 heat-set insert | 2 | Hold the module to the plate |
| M3 screws | 2 | Length **not recorded** |
| m1.4 x 3 self-tapping screws | a few | Hold the boards and covers |
| Finger boards, upper and lower | 1 each | See [shared](../shared/) |
| Micro servo + printed gear | 1 | Force feedback only. Model **not recorded** |

Plus the controller parts in [shared](../shared/).

## Assembly (draft)
1. Press the M3 inserts into the housing.
2. Glue the curl magnet into the magnet pinion. It must not wobble.
3. Slide RackSlidingSurface into the housing if you are using it.
4. Fit the finger rack and the magnet pinion. The rack should slide end to end and spin the pinion without catching.
5. Put the two curl sensors in their pockets, 90 degrees apart around the magnet, faces toward it. Fit SensorTop.
6. Put the splay sensor in its pocket, then solder the lower and upper boards to the sensors. Check for shorts with a multimeter after each board.
7. Fit the splay magnet and the bearing on the hand plate, then the bearing retainer. Screw the module down so it pivots freely.
8. Clip the rack to a fingertip ring, with a guide ring behind it.
9. Force feedback only: fit the ServoRack and servo last, and check the rack still moves freely when the servo is released.
10. Wire up and calibrate, see [shared](../shared/).

## Known problems
- The curl magnet leaks into the splay sensor: on one finger, splay moved about 1000 counts (of 4095) while the finger only curled.
- With a bar magnet and both sensors facing up and down, the signal is a dented loop and not a circle, so plain angle maths jumps. The path calibration in OpenGloves Helper works around it.
