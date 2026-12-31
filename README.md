# Poi's glove prototypes

Work-in-progress VR finger tracking and force feedback gloves, based on [LucidGloves](https://github.com/LucidVR/lucidgloves). These are unfinished prototypes, put up so you can pick out any parts that are useful to you. Proper parts guides come later.

| # | Variant | How it works | State |
|---|---|---|---|
| 1 | [PoiMod](1-poimod-rack-and-pinion/) | A toothed rack runs along each finger and turns a magnet over two hall sensors. Rework of LucidGloves Prototype 5 | Several printed versions |
| 1b | [Hinged finger rack](1-poimod-rack-and-pinion/hinged-rack/) | Racks for PoiMod that fold with the finger | Several clearance versions |
| 2 | [Vertical reel glove](2-vertical-reel-glove/) | A string on a spring reel pulls from each fingertip, with a hanging splay guide. Rework of LucidGloves Prototype 4 / 4.1 | **The last one tested** |
| 3 | [Flat reel test rig](3-flat-reel-test-rig/) | A reel lying flat, with a servo band brake. Single finger bench rig | Printed once. The brake grips the wrong way |
| 4 | [Glove v2](4-glove-v2-concept/) | 10 mm tall reels, one-way ratchet brake, digital angle sensors | Concept, not built |

[shared/](shared/) has the finger circuit boards, wiring and firmware links used by 1 and 2.

## Before you print
- The guides are **drafts written from the CAD and project notes**, not from a recorded build. Dry fit everything first.
- Anything marked **not recorded** is a size nobody has written down yet. Measure the CAD or your own part before ordering.
- Printer used: 0.4 mm nozzle, 0.2 mm layers, 3 walls. Clearances are about 0.2 mm.
- STLs are in mm. The STEP files open in Fusion, FreeCAD, SolidWorks and others.

## Credits and licence
- MIT, see [LICENSE](LICENSE).
- **LucidGloves** by Lucas (LucidVR) and contributors: the original design, firmware and rings. [MIT](shared/LICENSE-lucidgloves).
- **LucidGloves Fae mod** by Laura: the two-board finger layout that the sensor boards follow. [MIT](shared/LICENSE-fae-mod). [Repo](https://github.com/codingcatgirl/lucidgloves-fae-mod).
- **DasKatzchen's LucidGloves fork**: the sin/cos and splay firmware this build uses. [Repo](https://github.com/DasKatzchen/lucidgloves).
- PoiMod started from a STEP model that a LucidGloves Discord member drew from Lucas' Prototype 5 STLs. If that was you, open an issue so you can be credited by name.
- Some later parts, and these guides, were made with help from Claude.
