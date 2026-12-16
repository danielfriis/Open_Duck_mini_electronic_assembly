# Electrical parts

## In the TNKR kit

From the TNKR kit BOM, electrical items only.

| Part | Qty | Notes |
|---|---|---|
| Feetech STS3215 servo (7.4 V) | 14 | Legs, neck, head |
| SG90 9 g servo | 2 | Ears |
| Raspberry Pi Zero 2 W | 1 | Check for a header |
| SD card | 1 | |
| Servo control board | 1 | Waveshare Bus Servo Adapter (A) |
| MAX98357A I2S amplifier | 1 | |
| Speaker (4 Ω) | 1 | |
| Eye LEDs | 1 set | Two 1 W flashlight LEDs |
| 2S BMS | 1 | HX-2S-JH20 |
| 5 V regulator (UBEC) | 1 | Henge 5 A in TNKR's drawing. Input 7–25.2 V, 5 V / 6 V jumper |
| USB-C charger (2S) | 1 | |
| 18650 cell | 2 | |
| 18650 cell holder | 1 | |
| Slide switch, 3 lugs | 1 | Current rating unverified, see [02-battery-pack.md](02-battery-pack.md#switch-test) |
| 2.1 mm barrel jack | 1 | TNKR's wording. No step uses it, and TNKR does not say whether it is a plug or a socket. Use it for the head disconnect if you can make a matching pair |
| BNO055 IMU | 1 | |
| SPH0645 I2S microphone | 1 | |
| Foot contact switches | 4 | Two per foot, wired in parallel |
| Dupont wire | 1 | |
| Electric wire | 1 | Red only (confirmed on the kit). Used for all power leads; mark minus leads black. Gauge unverified |
| 50 cm micro-USB to USB-C cable | 2 | Pi ↔ servo board |
| Raspberry Pi camera | 1 | |

## Extras for this build

| Part | Qty | Example |
|---|---|---|
| Stripboard (copper strips, 2.54 mm) | 1 small piece | 50×100 mm is plenty |
| Male pin header, 1×40, 2.54 mm | 1 | Stripboard: two 2-pin pieces for the ear servos |
| Male pin header, 2×20, 2.54 mm | 1 | Only if your Pi has no header |
| WAGO 221-613 or 221-413 (3-way) | 2 (+1 spare) | Plus and minus split |
| 100 Ω resistor, 1/4 W | 2 | Eye LEDs. Not in the kit (confirmed). 3 if you wire a projector LED |
| Dupont housings and crimp pins | Assortment | Or cut female–female jumper wires in half |
| Heat-shrink tube | Assortment | |

Optional: inline fuse on the pack output. For the head disconnect: an XT30 pair, or the missing half of a 2.1 mm barrel pair.
