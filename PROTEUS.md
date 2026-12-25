---
name: proteus
description: Use when reviewing, fixing or finishing a Proteus 8 project (.pdsprj) - schematic (ISIS) or PCB (ARES) - especially single-sided school boards with wire jumpers, where the job is to reduce jumpers, improve placement, meet a project spec, or edit the project file directly.
---

# PROTEUS - fixing and finishing a Proteus 8 project

Learned on `808_akilli_ev.pdsprj` (Proteus 8.13, ESP32 smart-home board, 95.25 x 95.25 mm, single-sided copper).
The file-format notes were found by experiment on that one version. Re-check them before trusting them on another version.

## 1. Workflow

1. **Read the spec first** and turn it into a numbered checklist (board size, pad and track sizes, fixed parts, jumper rules).
2. **Never edit the original.** Work on a copy and record the SHA-256 of the original.
3. **Measure the starting point:** jumper count, jumpers under parts, minimum clearance, mains clearance, open nets, DRC/CRC.
4. **Schematic before PCB.** Pin swaps (for example ULN2003 channels) remove crossings for free.
5. **Placement before routing.** Most jumpers come from bad placement, not bad routing.
6. **Route, then check three ways:** your own geometry audit, Proteus DRC/CRC, and looking at the picture.
7. Report before/after numbers, and say what was not checked.

## 2. Schematic checklist

- Decoupling capacitors on VIN, 3V3 and EN, drawn beside the pins they serve.
- I2C pull-ups: mark "do not fit" if the display module already has them.
- Optional parts stay in the schematic with a note.
- ULN2003: COM (pin 9) to the coil supply; choose channels in the order the relays sit on the board.
- Section titles, notes, title block filled in.
- Extra parts (sockets, headers, screws) listed on sheet 2. Plain text does **not** appear in the BOM report.
- Changing the ULN wiring or adding parts renumbers automatic nets (`#00086` became `#00092`). Update the PCB net names too.

## 3. Placement rules

- Fixed connectors first, then relays beside the mains connector, then the driver IC beside the relay coils.
- Mains parts (triac, opto-couplers, their resistors) in one corner. No low-voltage copper between them.
- Regulator, its capacitors and its diode together, near the supply terminal.
- Tall parts must not block terminal screw access or the USB port.
- LEDs beside the relay or function they show.
- 1206 parts on the solder side can sit under modules and ICs.

## 4. Routing rules (single-sided)

| Item | Value used |
|---|---|
| Signal track / clearance | T20 / 20 th on the routing grid |
| Mains and relay contact track | T40, mask opened on the triac tracks |
| Mains to low voltage | far more than 10 th. For 230 V check the creepage table in the standard that applies |
| Jumper pad | V80 |
| Jumper direction | horizontal or vertical only |

- No jumper under relays, terminals, ICs or LEDs. Under a module on pin headers it is possible, but still count and report it.
- **Never put a jumper hole in or under an SMD pad.** The wire end sticks out exactly where the part must sit flat.
- A ground pour does not replace GND tracks unless every GND pad is really reached by it.
- When +12 V must alternate with the coil wires down a relay column, plan one supply jumper in the gap beside the relays.

## 5. Safety checks

- Resistor in series with mains: P = V²/R. 3.3 kΩ at 230 V is 16 W, so a ½ W part burns.
- 7805: P = (Vin − 5) × I. Above about 1 W it needs a heatsink.
- Do not power a board from mains before a qualified person has checked it.

## 6. File format notes (Proteus 8.13)

A `.pdsprj` is a ZIP: `ROOT.DSN` = schematic, `ROOT.LYT` = PCB, `ROOT.CDB` = part database, `PROJECT.XML`.
Integers are little-endian int32. 2540 units = 1 th. Y points up in the file.

- **Package names** are stored in DSN, CDB and LYT. Change all three. Names of equal length (`CAP10` / `R1206`) can be swapped without moving offsets.
- **DSN** pins hold absolute byte offsets to wires. Do not insert bytes in the middle. Adding graphics at the end of a sheet only needs the sheet directory pointers patched.
- **Track:** point count − 1, layer (0 = top, 15 = bottom), style, 21 attribute bytes, points, net name.
- **Via:** `3c000000 ffff0080`, style, position, net name.
- **2D line:** 76 bytes, layer number at byte 2 (19 = Bottom Resist).
- **Solder-side part:** add 65536 to the rotation field; pad layer mask `0f000000`.
- **Copper zone:** Proteus refills it on load. **Only rectangles loaded; other outlines crashed Proteus.**
- **Bit 131072 on a part is not "lock"**. It flips the silkscreen side.
- Proteus counts copper as joined only where a track **ends**. A pad centre in the middle of a track shows as "missing". End tracks at pad centres and split them at junctions.
- After loading, wait until "Changes Pending" is gone. Only then are the CRC and DRC results real.
- A coil net whose track started on a 1206 pad and went into a jumper lost its net name on load (grey track, 1 missing, 3 DRC errors). Starting that track on the relay's through-hole pad fixed it.
- The edge of a copper zone must not cut through a pad of another net. It gave DRC errors.
- The tab shown on opening comes from the `.workspace` file beside the project.

## 7. Tools (`tools\`)

| File | Use |
|---|---|
| `pdsboard.py` | read parts, pads, vias and tracks from a project |
| `audit.py file.pdsprj` | jumpers, clearances, open nets, jumpers under parts |
| `schfix.py` | schematic changes for this project |
| `mkspec.py` -> `spec.txt` | parts, pads, bodies and allowed regions for the optimizer |
| `opt.exe opt MIN SEED OUT SEEDS...` | placement and routing search |
| `joined.py file.pdsprj` | connectivity by shared vertices, close to how Proteus counts it |
| `view.py`, `clash.py` | draw a result, list conflicts |
| `mkpcb.py result in out` | write the result into a project |

The reader is written for files made by `mkpcb.py`. After Proteus re-saves a board, check that the track count is not 0 before trusting an audit.

## 8. Mistakes to avoid

- Trusting your own audit alone. Proteus found problems it missed.
- Restarting routing from zero after each small move. Re-route only the nets that changed; this was about 6 times faster.
- Counting jumpers before the layout is free of conflicts. A layout with shorts always looks better than it is.
- Pricing jumpers so high that the search prefers a short circuit.
- Closing Proteus windows you did not open.
