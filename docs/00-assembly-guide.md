# Step-by-step electrical assembly

This guide takes you through every electrical step, in build order. Each step says what to do and what to check before you go on. If a check fails, stop and fix it before you continue.

The steps fit into the TNKR guide. "TNKR 5" means step 5 in the TNKR assembly instructions. Do the mechanical steps from TNKR in between, as listed.

The reference pages hold the reasons and details: [battery pack](02-battery-pack.md), [power distribution](03-power-distribution.md), [head wiring](04-head-wiring.md), [header map](05-pinout.md). Wire IDs (W01…) refer to [connections.csv](../connections.csv) and the [wiring diagrams](01-overview.md).

## Before you start

**Tools:** soldering iron at about 350 °C, solder with a flux core, wire stripper, side cutter, heat-shrink tube and a heat gun or lighter, multimeter, small flat screwdriver, sewing needle, craft knife.

**Multimeter, two settings:**

| Setting | Use | Reading |
|---|---|---|
| Continuity (beep) | Is there a connection? | Beep = connected |
| 200 Ω, if your meter has no beeper (for example DT830B) | Is there a connection? | Near 0 Ω and steady = connected. A lone "1" at the left = open |
| 20 V DC | Voltages | The value in volts |

Test the meter first: touch the probes together. On 200 Ω it must show about 0.3–1.0 and stay steady. A reading that jumps around means a bad contact: press harder or scrape the metal clean.

**Wire colours:** red is always plus, black is always minus. The BMS midpoint wire (BM) gets any other colour: yellow, orange, white or green. A jumper wire with the Dupont plug cut off is fine for BM.

**The kit's wire:** the kit has one thick wire ("electric wire"), and it is red. Use it for every power lead, plus and minus. Mark each minus lead with black tape or black heat-shrink at both ends. Jumper wires (26–28 AWG) are for signals only: they cannot carry the servo current and do not clamp in a WAGO 221-613.

**Soldering two wires on one pad:** tin both wire ends. If the pad has a hole, the thick wire goes through the hole, and the thin wire goes on top. If not, twist the two tinned ends together, tin the twist and solder it on as one.

**Never:** solder onto a cell. Insert cells before the BMS wiring is finished. Connect anything with the switch on.

---

## Phase A — Battery pack on the bench

Do this before the mechanical build (TNKR 3–7). The holder stays empty until step C4.

### Your BMS pads

The kit's BMS is marked "20A". Its pads carry other names than the TNKR guide:

![Kit BMS](../diagrams/photos/bms-kit-pads.jpg)

| Printed on your board | Name in TNKR and this repo | Goes to |
|---|---|---|
| **0V** (corner, next to the four MOSFETs) | B− | Holder black |
| **4.2V** (short edge) | BM | Holder midpoint |
| **8.4V** (other corner) | B+ | Holder red |
| **⊖** (middle) | P− | Charger BAT−, WAGO minus |
| **⊕** (middle) | P+ | Charger BAT+, switch |

### A1. Midpoint lead on the holder (TNKR 3)

The BMS must see the voltage between the two cells. The holder has only red and black, so you add a third lead.

The two cells meet at the end of the holder with no wires. A spring for one cell and a flat plate for the other are one piece of metal there. On the outside of that end wall, the spring's rivet shows as a brass star.

![Holder inside](../diagrams/photos/holder-inside.jpg) ![Holder outside](../diagrams/photos/holder-outside.jpg)

1. Measure on 200 Ω, pressing hard: star to spring, then star to flat plate. Both must read near 0 Ω and stay steady.
2. If both are steady: scrape one point of the star bright, tin it, tin 3–4 mm of the BM wire, and join them in 2–3 seconds.
3. If a reading jumps or shows "1": do not use the star. Lever the metal piece out of its slot with a small screwdriver, solder the wire to it outside the holder, and push it back. Or tin a spot on the flat plate inside, bend a small hook on the tinned wire, hold it on the spot and touch it briefly with the iron.
4. Cut the lead to 8–10 cm.

**Check:** tug the wire gently. Measure from the BM wire to the spring inside: near 0 Ω, steady.

### A2. Test the BMS (before any solder)

**Check:** 0V to ⊖ must read **open** ("1", no beep). The protection MOSFETs sit between them and are off without cells. If it reads connected, the BMS is faulty: stop.

8.4V to ⊕ probably reads connected. That is fine either way.

### A3. Tin the pads and wire ends (TNKR 4)

1. Tin all five pads: 0V, 4.2V, 8.4V, ⊖, ⊕. Hold the iron on the pad until the solder flows flat and shiny. The copper is heavy and takes heat.
2. Strip 4–5 mm of the holder's red and black wires and the BM wire. Twist and tin them.

**Check:** no solder bridge between two pads. 0V to ⊖ still reads open.

### A4. Holder wires to the BMS (TNKR 5)

In this order:

1. Black to **0V** (W01).
2. BM wire to **4.2V** (W02).
3. Red to **8.4V** (W03). Not ⊕.

**Check:** tug each wire. No joint touches a neighbouring pad.

### A5. Output leads and charger (TNKR 6)

⊕ and ⊖ each take two wires: a thick output lead and a thin charger wire. Solder both now, thick first.

1. Cut a red and a black 18 AWG lead, about 20 cm each. They get trimmed in step C3, before the cells go in. Tin the ends.
2. Black 18 AWG to **⊖** (W08 start). Red 18 AWG to **⊕** (W06 start).
3. The kit's charger has four labelled pads. Use only the two on the battery side, at the end away from the USB-C socket:

   ![Kit charger](../diagrams/photos/charger-kit.jpg)

   | Charger pad | Goes to | Wire |
   |---|---|---|
   | **GND** (battery side) | BMS **⊖** | Black 20 AWG (W04) |
   | **BAT** | BMS **⊕** | Red 20 AWG (W05) |
   | VIN, GND (USB side) | Nothing | — |

   The two large slotted pads between GND and BAT are probably the same connections, made for thicker wire. On 200 Ω: the upper large pad to the GND hole and the lower large pad to the BAT hole should each read near 0 Ω. Use the holes or the large pads, whichever is easier.
4. Solder the charger **GND** wire to **⊖** first, on top of the black lead. Then the charger **BAT** wire to **⊕**.

**Check:** 0V to ⊖ still reads open. ⊕ to ⊖ does not read near 0 Ω. Put tape over the two free lead ends so they cannot touch each other.

### A6. Charge and match the cells (TNKR 7)

1. Charge both cells.
2. Measure each cell on 20 V DC.

**Check:** the two cells are within **0.05 V** of each other. If not, charge the low one further.

Leave the cells out. They go in at step C4, after the switch is wired.

---

## Phase B — Mechanical build with two electrical stops

Follow TNKR 8–32. Stop at these two steps:

### B1. Foot switches (TNKR 16)

Before you press the switches into the feet:

Each foot has **two** switches. They work in parallel: either one closing registers contact.

1. Use the **C** (COM) and **NO** lugs. Never NC.
2. Join the two switches of one foot with short wires: C to C, NO to NO (W56–W59).
3. Solder a wire to C and a wire to NO of one switch, long enough to run up through the neck to the Pi in the head, with slack for the legs to move. Use two colours, and mark left and right.

**Check:** on 200 Ω between the two long wires of a foot: open when no switch is pressed, near 0 Ω when you press either switch.

### B2. IMU (TNKR 31–32)

1. Solder the pin header to the IMU if it has none.
2. Four wires, long enough to reach the Pi in the head: VIN, GND, SDA, SCL. Dupont plugs at the Pi end.

They plug onto the Pi in step D10.

---

## Phase C — Power in the body (TNKR 33–40)

This phase changes TNKR's order on purpose: the switch and both leads are wired **before** the cells go in. Then you never cut or solder a live lead.

### C1. Pack into the frame (TNKR 33)

Place the holder with the BMS and charger in the pack position, as TNKR shows. No cells yet.

### C2. Mount the switch (TNKR 36)

Mount the slide switch in the frame.

### C3. Wire the switch and the WAGO inputs (TNKR 37)

The switch has three lugs. Ignore TNKR's pack connector and fuse: the kit has neither.

1. Slide heat-shrink over the red ⊕ lead. Trim the lead to length, then solder it to the **middle** lug (W06).
2. New red 18 AWG lead with heat-shrink: from one **outer** lug to **WAGO plus** (W07). Leave the other outer lug empty.
3. Shrink the heat-shrink over both lugs. The lugs are close together.
4. Trim the black ⊖ lead to length and put it in **WAGO minus** (W08).

With WAGO 221-613, every wire must be 20 AWG or thicker; thinner wire needs a 221-413. Strip 11 mm and push the wire in fully before you close the lever.

**Check:** the empty lug touches nothing. Plus and minus are in separate WAGO connectors.

### C4. Insert the cells (TNKR 34)

1. Switch **OFF**.
2. Follow the holder's + and − marks.
3. The bottom cell first (the one between 0V and 4.2V), then the top cell.

A small spark at the second cell is normal: the BMS capacitors charge.

### C5. Measure the pack (TNKR 35)

On 20 V DC:

| Between | Expect |
|---|---|
| 0V and 8.4V | 6.0–8.4 V |
| 0V and 4.2V | 3.0–4.2 V |
| 4.2V and 8.4V | 3.0–4.2 V |
| ⊖ and ⊕ | About the same as 0V to 8.4V |

If ⊖ to ⊕ reads 0 V, the BMS is asleep. Plug in USB-C for a few seconds to wake it.

### C6. Test the switch (TNKR 38)

Measure from the used outer lug to ⊖, in both switch positions.

**Check:** 0 V in one position, pack voltage in the other. The pack voltage position is ON. Mark it on the switch case.

**Switch OFF.** It stays off whenever you connect anything.

### C7. WAGO split and servo board (TNKR 39)

Switch OFF.

| WAGO | Input | Output 1 | Output 2 |
|---|---|---|---|
| Plus | Switch outer lug (W07) | Servo board DC+ (W09) | UBEC IN+ (W11, step C8) |
| Minus | Black ⊖ lead (W08) | Servo board DC− (W10) | UBEC IN− (W12, step C8) |

1. Red 18 AWG from WAGO plus to the servo board's green screw terminal **DC+**. Black 18 AWG from WAGO minus to **DC−**. Do not use the round DC jack. Fasten the screw terminal first, then put the wires in the WAGO connectors.
2. Servo board jumpers: **VM** and **ON**. The **A/B** jumper on **B** (USB control).

**Check:** plus and minus are in separate WAGO connectors. Tug each wire. Switch ON: the servo board's PWR LED lights. Switch OFF.

### C8. UBEC feed (TNKR 40)

1. 20 AWG red and black from UBEC **IN+** and **IN−**, through the neck, to the third ports of WAGO plus and WAGO minus. Connect the UBEC end first.
2. Optional head disconnect: put a 2.1 mm barrel pair or an XT30 pair in this line. The socket goes on the pack side.
3. UBEC jumper on **5 V**.

**Check:** nothing on the UBEC output yet. Switch ON. UBEC output reads **5.0 V ± 0.1**. Switch OFF.

---

## Phase D — Head (TNKR 41–53)

Switch OFF for the whole phase, except for the checks that say ON.

### D1. Pi header (TNKR 43)

If your Pi Zero 2 W has no pin header, solder a 2×20 header before you mount it.

### D2. Build the stripboard

![Stripboard](../diagrams/stripboard.svg)

1. Cut a stripboard piece 2 strips wide and 7 holes long. Score along a hole row with the craft knife on both sides, then snap it over a table edge.
2. Mark the top strip **GND** and the bottom strip **5V**.
3. Solder a 2-pin header across both strips in column 5 and in column 6, for the ear servos.
4. Column 1: UBEC output. Red to 5V, black to GND (W13, W14).

**Check:** before power, 5V to GND reads open. Then switch ON: 5.0 V ± 0.1 between the strips. Switch OFF.

5. Column 2: red and black 22 AWG with Dupont plugs at the other end, for the Pi (W15, W16).
6. Column 3: red and black 22 AWG for the amplifier (W17, W18).
7. Column 4: one black wire for the LED cathodes (W34).
8. Mount the board with double-sided foam tape between the UBEC and the Pi.

**Check:** 5V to GND still reads open.

### D3. Pi power (TNKR 44)

Column 2 red on **pin 2**, black on **pin 6**. Use the [header map](05-pinout.md): pin 1 is the square pad on the inner row, even pins sit on the board edge.

Never plug a power supply into the Pi's PWR port while the UBEC feeds pin 2.

### D4. USB data (TNKR 45)

USB cable from the servo board's USB-C to the Pi's **middle** micro-USB, marked USB (W51). The corner port (PWR) stays empty.

### D5. Ear servos (TNKR 46)

The signal wire goes straight to the Pi. Power comes from the stripboard.

For each servo:

1. In the servo plug, lift the small plastic latch next to the **orange** wire with a needle. Slide the orange terminal out.
2. Put heat-shrink over the bare terminal and shrink it.
3. Plug the remaining housing (brown and red) onto the stripboard header: brown on **GND**, red on **5V**. The empty cavity hangs over the 5V edge.
4. Orange terminal onto the Pi: right ear on **pin 32**, left ear on **pin 33** (W37, W41). Too short? Extend it with a male–female jumper.

**Check:** on 200 Ω, each servo's brown wire to the GND strip reads near 0 Ω. Reversed, the servo gets reverse polarity.

### D6. Leg servo buses (TNKR 47)

Left leg lead into **servo bus 1**, right leg lead into **servo bus 2** on the servo board (W52, W53). Direction is set in software.

### D7. Amplifier and speaker (TNKR 49)

1. Column 3 red to amplifier **VIN**, black to **GND**.
2. Speaker to **SPK+** and **SPK−** (W19, W20).
3. Amplifier **DIN** to Pi **pin 40** (W25).

BCLK and LRC of the amplifier come from the microphone in step D8.

### D8. Microphone (TNKR 50)

Power first, then signals. Each Pi pin gets one wire; the clocks continue from the microphone pads to the amplifier.

1. Mic **3V** to Pi **pin 17**. Mic **GND** to Pi **pin 39** (W27, W28).
2. Mic **BCLK** to Pi **pin 12** (W21). A short wire from the same mic BCLK pad to amplifier **BCLK** (W22).
3. Mic **LRCL** to Pi **pin 35** (W23). A short wire from the same mic LRCL pad to amplifier **LRC** (W24).
4. Mic **DOUT** to Pi **pin 38** (W26).
5. Leave **SEL** open.

### D9. Eye LEDs (TNKR 51)

1. Solder a 100 Ω resistor to the **+** leg (anode) of each LED.
2. Right eye resistor to Pi **pin 16**, left eye resistor to Pi **pin 18** (W29–W32).
3. Join the two **−** legs (cathodes) with a short wire. Solder the column 4 black wire to the joint (W33, W34).

The eyes glow dimly. That is expected with 1 W LEDs on a 3.3 V pin.

TNKR now also shows a third LED (projector) on **pin 22**, same circuit: 100 Ω on the anode, cathode joined with the others. Wire it only if your kit has one.

### D10. Feet and IMU on the Pi (TNKR 53, 32)

| Wire | Pi pin | ID |
|---|---|---|
| Left foot NO | 15 | W47 |
| Left foot C | 20 | W48 |
| Right foot NO | 13 | W49 |
| Right foot C | 14 | W50 |
| IMU VIN | 1 | W43 |
| IMU GND | 9 | W44 |
| IMU SDA | 3 | W45 |
| IMU SCL | 5 | W46 |

TNKR puts the feet grounds on pin 9 and now moves the IMU ground to pin 30. Any GND pin works. This build gives every wire its own pin.

### D11. Camera (TNKR 48)

Lift the latch on the Pi's camera connector, push the ribbon cable in straight, and press the latch down (W55).

### Check D: the header

Compare every wire on the header with the [header map](05-pinout.md). One wire per pin. Nothing in the PWR port.

---

## Phase E — Close the robot (TNKR 54–60)

Route the wires through the neck without tension. Move the neck and the legs through their full range before you close anything: no wire may pull or pinch.

---

## Phase F — First power-on and charge (TNKR 61–62)

### F1. Power-on

1. Switch ON.
2. The Pi boots without an under-voltage warning.
3. Run `python3 mini_bdx_runtime/mini_bdx_runtime/feet_contacts.py` and press each foot.

The full list is in the [bring-up checklist](06-bring-up.md).

### F2. First charge

1. **Switch OFF.** With the switch on, the Pi and the servos load the pack and the charge may not finish.
2. Plug in USB-C. Check the charger LED. The pack rises toward 8.4 V.
3. After the charge, measure each cell: 0V to 4.2V and 4.2V to 8.4V. Both should be within 0.05 V.

### In use

- Recharge when the pack rests at about 7.0–7.2 V. The UBEC needs 7 V in.
- The switch cuts only the plus side after it. The cells, the BMS, the charger and all minus wires stay live. For work on the pack, take the cells out.
