# 4. Glove v2 (concept)

**Nothing here has been built.** Forces and fits are calculated and the hand in the pictures uses guessed finger sizes.

A thinner version of the reel glove: 10 mm tall flat reels, a steel band brake with a one-way ratchet, and digital angle sensors for curl and splay.

![Assembly](images/assembly.png)

| Look at | For |
|---|---|
| [BUILD_PLAN.md](BUILD_PLAN.md) | The design, build steps, shopping list and open questions |
| [RESIN_PLATE_1.md](RESIN_PLATE_1.md) | The first resin test plate: what each piece is, how one reel goes together, what to measure |
| [images](images/) | Section drawings and three short animations |

## Files
| STL | What |
|---|---|
| [resin_plate_1.stl](stl/resin_plate_1.stl) | 55 test pieces, 126 x 74 mm, for a resin printer |
| [resin-ratchet](stl/resin-ratchet/) | Ratchet wheel, drum and gap test on their own |
| `*_segment_*_guide.stl` in [stl](stl/) | String guide rings, exported from the CAD hand with guessed finger sizes |

![Guide rings and test plate](images/printed-parts.png)

## Main parts
MT6701 angle sensors, 1.7 g servos (3.7 to 4.2 V only, not 5 V), 0.05 mm stainless strip for springs and brake bands, 6 x 2.5 mm diametric magnets, 682 bearings (2 x 5 x 1.5 mm), one MR106 bearing per splay guide, 2 mm steel pins, PTFE tube, TPU, ESP32. Quantities and links are in the [build plan](BUILD_PLAN.md).
