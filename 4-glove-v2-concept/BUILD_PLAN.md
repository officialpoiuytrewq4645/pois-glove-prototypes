# Marionette Gloves v2: build plan

Updated 2026-12-30. Nothing here has been built yet. Forces and fits are calculated. Prices are US$ from listings, before postage.

## Design as it stands

| Part | Choice | Sketch |
|---|---|---|
| Reel | 9.4 mm tall, string on a 10.6 mm spool, held at both ends | [7](images/7_level_spool.png) |
| Return spring | Two 0.05 x 3 mm stainless strips, about 300 mm long, wound in through a slot | [7](images/7_level_spool.png) |
| Brake | Steel band on a TPU ring, pulled by a 1.7 g servo; one-way ratchet inside the drum | [9](images/9_brake_tpu_ring.png) |
| Curl and splay sensing | MT6701 magnetic angle chips, digital (SSI) | [7](images/7_level_spool.png), [10](images/10_knuckle_guide.png) |
| Splay guide | About 7 mm tall, pivot 10 mm behind the knuckle, badge reel steel insert at the tip | [10](images/10_knuckle_guide.png) |
| Finger guides | Two short tubes per finger on sewn TPU saddles, strap underneath | [11](images/11_finger_guides.png), [13](images/13_glove_stitch_map.png) |
| Hand mount | Flexible base, one stiff tile per finger, clips to a sewn non-stretch patch, linked to a wrist strap | [12](images/12_hand_mount.png), [13](images/13_glove_stitch_map.png) |
| Main board | On the wrist, flat cable to the hand | [12](images/12_hand_mount.png) |
| VR tracker | Must sit on the HAND, not the wrist, or bending the wrist breaks hand tracking. Reserve the space between the reels and the wrist | not drawn |
| Battery | Off the hand: forearm or belt | not drawn |

## Found by the 3D assembly (2026-12-30)

Fusion design "Marionette Gloves - Glove v2 assembly", films in [animation](images/). The hand is a mock-up with guessed finger sizes, so check the first two against the step 0 measurements.

| Finding | What to do |
|---|---|
| A full fist pulls about 42 mm of string, 1.25 spool turns. The angle chip reads the same again after one turn, reached at about 76% of the curl | Firmware must count turns. Spring must work over 45 mm or more, not 40 |
| The ratchet as modelled for the resin test is 2.4 mm tall. Sketch 7 allowed 1.8 mm, so the reel is 10.0 mm tall, not 9.4 | Thin the ratchet to 1.8 mm in step 3, or accept 10 mm |
| Saddles and straps on neighbouring fingers touch when the fingers curl together | Saddles cut narrower in the model already. Strap has to be thin and soft at the sides |
| A 15 degree splay turns the guide about 10 degrees | Calibration handles it |

## Steps

Each step has to pass before spending on the next. Steps 1, 2 and 3 can run side by side.

**0. Free checks (Poi)**
- [ ] Fabric: mark 10 cm, pull lengthwise and widthwise. Barely stretches = patches.
- [ ] Measure a badge reel steel insert: hole, outside diameter, length.
- [ ] Measure knuckle to knuckle spacing, and string travel from open hand to fist, for each finger.
- [ ] Wear the current glove and record ten slow fists without spreading the fingers.

**1. Finger mount on one finger**
- [ ] Claude: model the saddle and tip cap. Poi: print in TPU, sew onto a snug glove, use PTFE offcuts.
- Pass: put on and taken off ten times, the saddles land within about 1 mm, and nothing tips or kinks when the string is pulled hard.

**2. First resin plate: fits, ratchet and a reel turned by hand**, see [RESIN_PLATE_1.md](RESIN_PLATE_1.md)
- [x] Claude: model and lay out the plate. No bought parts needed.
- [ ] Poi: print, assemble with superglue, fill in the results table.
- Pass: a spool gap that turns freely, a ratchet that turns freely one way and holds 500 g the other, a screw pilot that doesn't crack.

**3. Same reel with the real parts** (magnet, bearing, steel spring, band and servo from the shopping list)
- [ ] Claude: put the measured gaps into the model, add the sensor and servo mounts, plus a small test sketch for the ESP32.
- Pass, spring: pulls 40 to 60 g steadily over 45 mm of string, and still does after a few hundred pulls.
- Pass, brake: holds 500 g, and lets go cleanly.
- Pass, sensor: smooth angle over a full turn, and turns counted correctly past one.

**4. One complete finger on the hand**
- [ ] Reel, ratchet, splay guide and saddles together, on a single clip-on tile.
- Pass: comfortable for 30 minutes, curl and splay repeat, and the brake feels right. **This is the go or no-go point.**

**5. Electronics**
- [ ] Sensor boards and a proper wrist board, replacing the hand-soldered one.
- [ ] Firmware: read the digital chips, then add the missing splay-against-curl correction.

**6. Full left hand:** four fingers, thumb, tracker, battery, own glove if wanted. **7. Right hand.**

## Shopping

**Buy now, enough for one finger (roughly $27 to $43)**

| Item | Qty | Price seen | Notes |
|---|---|---|---|
| [1.7 g servo, 0.09 kg-cm at 3.7 V](https://www.newpah.com/products/1-7g-digital-micro-servo-np0017psm) | 2 | $1.84 each | Rated for 3.7 to 4.2 V, so NOT straight off 5 V |
| [301 stainless sheet, 0.05 x 100 x 1000 mm](https://www.ebay.com/itm/137224378547) | 1 | $8.36 | Ask the seller: must be full hard or spring temper. Does springs and brake bands |
| [Magnet 6 x 2.5 mm, diametric](https://radialmagnet.com/our-magnets/n35-nicuni-d6mmax2-5mm/) | 10 | $0.80 each | Must say diametric |
| [MT6701 sensor module](https://www.aliexpress.com/item/1005010403951541.html) | 2 | $1 to $4 each | For the bench only. Pins for CSN, CLK and DO must be broken out |
| [682 open bearing, 2 x 5 x 1.5 mm](https://www.aliexpress.com/i/2261800118383805.html?gatewayAdapt=4itemAdapt) | 10 | $4.52 per pack | |
| Local: snug stretchy glove liners, polyester thread, thin hook-and-loop, 2 mm steel pin | | not priced | |

**Buy once steps 1 to 3 pass, for step 4:** one 6 x 10 x 2.5 open bearing (MR106) and one small diametric magnet for the splay guide.

**Wait until step 4 passes:** the rest of those bearings and magnets, bare sensor chips, circuit boards, flat cable and connectors, servos for every finger, ceramic eyelets if the steel inserts can't be found.

**Check you already have:** TPU, PTFE offcuts, string, m1.4 screws, an ESP32, badge reels.

## Unknowns, most likely to change the design first

| Unknown | Settled by | If it fails |
|---|---|---|
| Hand-wound spring force and life | Step 3 | Strip cut from a badge reel spring, or a thicker, narrower strip |
| TPU brake grip and clean release | Step 3 | Toothed drum with a catch: on or off only |
| Glove mounts landing in the same place | Step 1 | Tighter glove, longer saddles |
| Resin ratchet at this size | Step 2 | Bigger drum or a bought one-way clutch, both taller |
| Small servo strength, heat and noise | Step 3 | Bigger servo moved to the wrist |
| False splay repeating or not | Steps 0 and 4 | Repeats: firmware. Varies: mount |
| Thin sensor chip supply: [listings disagree on stock](https://www.lcsc.com/product-detail/Position-Sensor_Magn-Tek-MT6701QT-STD_C2913974.html) | Before step 5 | Thicker version, about 1 mm taller |
| Splay magnet: no 4 x 2 mm diametric source found yet | Before step 4 | 4 x 2.5 mm, guide 0.5 mm taller |
| VR tracker fit and weight on the hand | Before step 6 | Smaller tracker |
| Fingertip electrodes | Separate project | Tip cap keeps the pad side open |
