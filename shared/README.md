# Shared electronics and firmware

Used by [PoiMod](../1-poimod-rack-and-pinion/) and the [vertical reel glove](../2-vertical-reel-glove/).

## Controller
| Part | Per hand |
|---|---|
| FireBeetle ESP32 (or another classic ESP32) | 1 |
| CD74HC4067 16-channel multiplexer | 1 |
| SS49E / OH49E hall sensors | 15 |

### Wiring
Multiplexer signal pin to **GPIO35**. Select pins: **S0 = GPIO27, S1 = GPIO14, S2 = GPIO12, S3 = GPIO13** (`PINS_MUX_SELECT` in the firmware).

| Finger | Curl 1 | Curl 2 | Splay |
|---|---|---|---|
| Thumb | 0 | 1 | 2 |
| Index | 3 | 4 | 5 |
| Middle | 6 | 7 | 8 |
| Ring | 9 | 10 | 11 |
| Pinky | 12 | 13 | 14 |

Channel 15 is an optional supply voltage reference.

> **Check the voltage first.** The sensors' output follows their supply. Run from 5 V, they can put more than 3.3 V on the ESP32's input and damage it. Power the sensors and multiplexer from 3.3 V, or divide the signal down. The board files label the supply +5V.

## Finger boards ([pcb](pcb/))
| Board | Holds | State |
|---|---|---|
| `finger_upper` | Two curl sensors, servo header, 6-pin cable connector | KiCad files, schematic, gerber zip |
| `finger_lower` | Splay sensor, three wires to the upper board | KiCad files, schematic, gerber zip |
| `finger_upper_v2`, `finger_lower_v2` | New layouts | KiCad files only, no gerbers. Not known to have been made |

- The cable connector is a Hirose DF13, 6 pins: +5V, SIN, COS, SPLAY, SERVO, GND.
- **Naming trap:** the Fae mod calls these the other way round. Our upper board is Fae's "bottom PCB".
- Our connector is numbered from +5V, Fae's control board from GND. With the wrong cable, power and ground swap. Check with a multimeter before plugging in.
- The [Fae mod](https://github.com/codingcatgirl/lucidgloves-fae-mod) has an ESP32-S3 control board with an input per sensor and no multiplexer. That is the planned next step.

## Firmware and PC software
- Firmware: [lucidgloves, `helper-firmware` branch](https://github.com/officialpoiuytrewq4645/lucidgloves/tree/helper-firmware). Turn on `USING_MULTIPLEXER` and `USING_SPLAY`, and set the pins as above.
- PC side: [OpenGloves Helper](https://github.com/officialpoiuytrewq4645/opengloves-helper), for calibration and SteamVR setup.

## If a reading looks wrong
| Symptom | Likely cause |
|---|---|
| Stuck in the middle | Unsoldered leg, sensor in backwards, or no magnet |
| Stuck at 0 | Channel grounded or unpowered |
| Flat at the top of the range | Too much voltage or the magnet is too close |
| Splay follows curl exactly | Curl and splay wires swapped |
| Curl runs backwards | A sensor is flipped, or the two curl wires are swapped |
