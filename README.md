# RackLift5: 3D print files

All 3D-printed parts of the RackLift5 rack-climbing robot: **57 different parts, 91 pieces, about 2.0 kg of PETG** (estimate).

For a price quote: [`print_list.csv`](print_list.csv) has every file, quantity, size and setting.

## What matters most: strong, durable, no slack

These are working parts of a robot that climbs a rack and carries a load. They are not display models.

**Strong and durable**

- Use new, **dry PETG** of a good brand. No PLA, no recycled or mixed filament.
- The walls and infill in the table are the **minimum**. More is fine, less is not.
- Layers must bond well: 240-245 C nozzle, 30-50 % fan, no cold draught. A part that splits between layers cannot be used.
- Keep the given orientation: it puts the layers in the strong direction.
- One solid piece: please do not cut parts, glue them or repair cracks.

**No slack (no loose fits)**

- Accuracy matters more than speed. Outer walls about 35 mm/s, seams away from holes, gear teeth and sliding faces.
- Calibrate flow and elephant-foot compensation first. A 20 mm test cube should measure 20.0 mm +-0.1.
- Bearings must need a firm push by thumb and must not wobble or turn in their hole. Check this with the test plate.
- Print matching parts on the same printer with the same filament: R47 / R48 / R50 / R51 / R52 / R57 (they slide in each other), all gears and all racks.
- Do not sand, drill or heat the parts to make them fit. Tell us instead, and we change the file.

**Please do not deliver parts with** warped faces, gaps between walls, missing layers, stringing in holes or broken ribs.

## Please read before printing

- **Material: PETG.** Units are **millimetres**. Print at 100 % scale, do not resize.
- `_x2` in a file name = print 2 pieces.
- **Print `0_test_first` first.** Our ball bearings are pushed into it to check the hole size of the printer.
- Bearing holes have six small ribs inside. They are wanted: please do not remove, sand or drill them.
- Holes and sliding faces must be clean, with no support marks.
- Default: 0.2 mm layers, 4 walls, 5 top / 5 bottom layers, 40 % gyroid, 5 mm brim, tree supports from the build plate only. The table has the exceptions.
- Gears and racks: flat on the bed, 100 % infill, no fuzzy skin.
- Where no orientation is given: largest flat face down, chosen so that bearing holes and sliding faces get no supports.
- The engraved text (such as `P01-B01`) is the part number. Please keep the pieces sorted by it.

## Test plate (`0_test_first`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [TEST-BEARING](0_test_first/TEST-BEARING_x1.stl) | **1** | 92 x 83 x 5 | 22 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Bearing fit test plate (print first) |

## Swivel legs (`1_legs`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [P01](1_legs/P01_x2.stl) | **2** | 105 x 88 x 67 | 47 | PETG · 0.2mm · 4 walls · 40% gyroid · Tree supports · 5 mm brim | deck down, tree supports | Swivel Carriage Pod (40T gear is now P11) |
| [P11](1_legs/P11_x2.stl) | **2** | 52 x 52 x 8 | 7 | PETG · 0.2mm · 4 walls · 40% gyroid · 5 mm brim · no supports | flat | 40T Swivel Gear (separate print) |
| [P01-RET](1_legs/P01-RET_x2.stl) | **2** | 22 x 22 x 6 | 2 | PETG · 0.2mm · 100% infill (~4 min print) |  | Bottom 608ZZ Retaining & Sealing Ring (Ø21.8 × Ø14.0 × 5.9 mm) |
| [P02](1_legs/P02_x2.stl) | **2** | 88 x 50 x 35 | 22 | PETG · 0.2mm · 4 walls · 40% gyroid | back face down | Motor Can Cap (Removable +Y) |
| [P03](1_legs/P03_x2.stl) | **2** | 52 x 26 x 24 | 8 | PETG · 0.2mm · 4 walls · 40% gyroid | front plate down | Pinion Cover (623ZZ Outboard Housing) |
| [P04](1_legs/P04_x2.stl) | **2** | 89 x 55 x 38 | 61 | PETG · 0.2mm · 4 walls · 40% gyroid | top plate down | Fixed Body Mount (Servo Cage + Top M8 Boss) |
| [P04-SP1](1_legs/P04-SP1_x2.stl) | **2** | 12 x 12 x 12 | 1 | PETG · 0.15mm · 100% infill |  | Swivel Axle Bottom Spacer (Ø12 OD × Ø8.10 ID × 12.0 mm) |
| [P04-SP2](1_legs/P04-SP2_x2.stl) | **2** | 12 x 12 x 4 | 0 | PETG · 0.15mm · 100% infill |  | Swivel Axle Middle Spacer (Ø12 OD × Ø8.10 ID × 4.5 mm) |
| [P04-SP3](1_legs/P04-SP3_x2.stl) | **2** | 12 x 12 x 2 | 0 | PETG · 0.15mm · 100% infill |  | Swivel Axle Top Spacer (Ø12 OD × Ø8.10 ID × 1.5 mm) |
| [P05](1_legs/P05_x2.stl) | **2** | 27 x 27 x 8 | 4 | PETG · 0.15mm · 100% infill | flat | 20T Swivel Servo Gear |
| [P06](1_legs/P06_x2.stl) | **2** | 24 x 24 x 10 | 3 | PETG · 0.15mm · 100% infill | flat | 14T Climb Pinion Gear |
| [RET](1_legs/RET_x2.stl) | **2** | 10 x 10 x 3 | 0 | PETG · 0.15mm · 100% infill | flat | Pinion Shaft Retainer Collar |
| [P08-UP](1_legs/P08-UP_x1.stl) | **1** | 35 x 30 x 28 | 8 | PETG · 0.15-0.2mm · 4 walls |  | Crossing 49E Hall Sensor Bracket, upper leg H1 |
| [P08-LO](1_legs/P08-LO_x1.stl) | **1** | 35 x 30 x 28 | 8 | PETG · 0.15-0.2mm · 4 walls |  | Crossing 49E Hall Sensor Bracket, lower leg H2 (mirrored) |
| [XP-LCM](1_legs/XP-LCM_x4.stl) | **4** | 37 x 28 x 25 | 8 | PETG · 4 walls · 50% gyroid |  | Pod Center-Presence Deadbolt Trigger Cam (20° Ramps) |

## Forklift (`2_forklift`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [R46A](2_forklift/R46A_x1.stl) | **1** | 180 x 175 x 32 | 240 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Front Forklift Sloped Deck, Skid Channels & 7mm Stop Wall |
| [R46B](2_forklift/R46B_x1.stl) | **1** | 105 x 97 x 47 | 165 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Bolt-On Rear 17HS4401 Motor, KP08 & Rack-Tail Housing |
| [R47](2_forklift/R47_x1.stl) | **1** | 167 x 46 x 8 | 15 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Fixed Base Guide Rail + Solid Rack (Left) |
| [R48](2_forklift/R48_x1.stl) | **1** | 167 x 46 x 8 | 15 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Fixed Base Guide Rail + Solid Rack (Right) |
| [R50](2_forklift/R50_x1.stl) | **1** | 162 x 107 x 14 | 24 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot compensation 0.15mm |  | Stage-1 55° MGN Linear-Rail H-Carriage (+120 mm) |
| [R51](2_forklift/R51_x1.stl) | **1** | 272 x 12 x 8 | 14 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot compensation 0.15mm |  | Stage-2 Fork Tine + 55° MGN Carriage & Tail Hook (L) |
| [R52](2_forklift/R52_x1.stl) | **1** | 272 x 12 x 8 | 14 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot compensation 0.15mm |  | Stage-2 Fork Tine + 55° MGN Carriage & Tail Hook (R) |
| [R53](2_forklift/R53_x1.stl) | **1** | 78 x 72 x 19 | 38 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Removable Under-Tray Rear Cantilever Tie Plate |
| [R54](2_forklift/R54_x1.stl) | **1** | 18 x 18 x 3 | 1 | PETG · 0.15-0.2mm · 100% infill | flat | 16T MOD=1.0 Spur Pinion (Left, 683ZZ Hub) |
| [R55](2_forklift/R55_x1.stl) | **1** | 18 x 18 x 3 | 1 | PETG · 0.15-0.2mm · 100% infill | flat | 16T MOD=1.0 Spur Pinion (Right, 683ZZ Hub) |
| [R56](2_forklift/R56_x1.stl) | **1** | 109 x 101 x 13 | 39 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Screwed Top Motor & Fork-Tail Enclosure + Seam Bridge Lid |
| [R57-LEFT](2_forklift/R57-LEFT_x1.stl) | **1** | 167 x 8 x 6 | 9 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot compensation 0.15mm |  | Screwed 55° MGN/T-Slot Linear Hold-Down Guide Rails |
| [R57-RIGHT](2_forklift/R57-RIGHT_x1.stl) | **1** | 167 x 8 x 6 | 9 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot compensation 0.15mm |  | Screwed 55° MGN/T-Slot Linear Hold-Down Guide Rails |
| [R58](2_forklift/R58_x1.stl) | **1** | 174 x 81 x 22 | 37 | PETG · 0.2mm · 4 walls · 100% infill |  | 1-Piece Center-Bay Overhead Shroud + Integrated 688ZZ Arch & Full Front L-Apron |

## Body, covers, electronics cases (`3_body_and_covers`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [R40](3_body_and_covers/R40_x1.stl) | **1** | 98 x 89 x 38 | 111 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Body Column Collar |
| [R41](3_body_and_covers/R41_x1.stl) | **1** | 201 x 114 x 94 | 159 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Tray Boom (Column -> TAL220 Load Cell) |
| [R42](3_body_and_covers/R42_x1.stl) | **1** | 111 x 94 x 58 | 115 | PETG · 0.2mm · 3-4 walls · 25% gyroid |  | Battery / Electronics Counterweight Pod |
| [R43](3_body_and_covers/R43_x1.stl) | **1** | 93 x 58 x 12 | 15 | PETG · 0.2mm · 3 walls · 25% gyroid |  | Battery Pod Lid |
| [R45](3_body_and_covers/R45_x1.stl) | **1** | 102 x 90 x 10 | 11 | PETG · 0.2mm · 4 walls · 50% gyroid |  | Live Wishbone (TAL220 -> R44 Tray) |
| [P07-H1](3_body_and_covers/P07-H1_x1.stl) | **1** | 80 x 36 x 21 | 50 | PETG · 0.2mm · 4 walls · 50% gyroid |  | Column Anti-Crush Plug (Top, Behind H1) |
| [P07-BODY](3_body_and_covers/P07-BODY_x1.stl) | **1** | 64 x 36 x 21 | 40 | PETG · 0.2mm · 4 walls · 50% gyroid |  | Column Anti-Crush Plug (Middle, Behind R40) |
| [P07-H2](3_body_and_covers/P07-H2_x1.stl) | **1** | 80 x 36 x 21 | 49 | PETG · 0.2mm · 4 walls · 50% gyroid |  | Column Anti-Crush Plug (Bottom, Behind H2) |
| [P10-UP](3_body_and_covers/P10-UP_x1.stl) | **1** | 146 x 141 x 111 | 97 | PETG · 0.2mm · 3 walls · 25% gyroid |  | Upper Leg Protective Hood |
| [P10-LO](3_body_and_covers/P10-LO_x1.stl) | **1** | 146 x 141 x 111 | 95 | PETG · 0.2mm · 3 walls · 25% gyroid |  | Lower Leg Protective Hood |
| [R60](3_body_and_covers/R60_x1.stl) | **1** | 176 x 131 x 48 | 88 | PETG · 0.2mm · 4 walls · 35% gyroid |  | Body PCB Cooling Enclosure + 5015 Blower Bracket + Wire Guides (Zone A) |
| [R61](3_body_and_covers/R61_x1.stl) | **1** | 105 x 102 x 27 | 17 | PETG · 0.2mm · 3 walls · 30% gyroid |  | Body PCB Vented Protective Lid (Zone A) |
| [P12-UP](3_body_and_covers/P12-UP_x1.stl) | **1** | 76 x 57 x 35 | 23 | PETG · 0.2mm · 3 walls · 30% gyroid |  | H1 Upper Leg Hub Enclosure + Umbilical Guide (Zone D) |
| [P13-UP](3_body_and_covers/P13-UP_x1.stl) | **1** | 60 x 41 x 25 | 5 | PETG · 0.2mm · 3 walls · 30% gyroid |  | H1 Upper Leg Hub Vented Protective Lid (Zone D) |
| [P12-LO](3_body_and_covers/P12-LO_x1.stl) | **1** | 76 x 57 x 35 | 20 | PETG · 0.2mm · 3 walls · 30% gyroid |  | H2 Lower Leg Hub Enclosure + Umbilical Guide (Zone C) |
| [P13-LO](3_body_and_covers/P13-LO_x1.stl) | **1** | 60 x 41 x 25 | 5 | PETG · 0.2mm · 3 walls · 30% gyroid |  | H2 Lower Leg Hub Vented Protective Lid (Zone C) |

## Rail racks and crossing locks (`4_rails_and_crossings`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [XP-RCK](4_rails_and_crossings/XP-RCK_x4.stl) | **4** | 169 x 10 x 5 | 6 | PETG · 0.15mm · 100% infill |  | Turntable Movable Rack Segment |
| [XP-LBK](4_rails_and_crossings/XP-LBK_x4.stl) | **4** | 66 x 57 x 12 | 4 | PETG · 4 walls · 50% gyroid |  | Crossing Center-Presence Deadbolt Guide & Anti-Wobble Bracket |
| [XP-LRC](4_rails_and_crossings/XP-LRC_x4.stl) | **4** | 45 x 44 x 16 | 2 | PETG · 4 walls · 100% infill |  | Crossing Center-Presence Seesaw Rocker Lever (1:1.33) |
| [RK-VMB](4_rails_and_crossings/RK-VMB_x2.stl) | **2** | 70 x 10 x 5 | 2 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Vertical Middle Bridge (69.69 mm) |
| [RK-VUP-1](4_rails_and_crossings/RK-VUP-1_x2.stl) | **2** | 169 x 10 x 5 | 6 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Vertical Climb Start (169.05 mm) |
| [RK-VUP-2](4_rails_and_crossings/RK-VUP-2_x4.stl) | **4** | 169 x 10 x 5 | 6 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Vertical Climb 36P Mid Strip (169.45 mm) |
| [RK-VUP-3](4_rails_and_crossings/RK-VUP-3_x2.stl) | **2** | 156 x 10 x 5 | 5 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Vertical Climb Top Cap (155.81 mm) |
| [RK-HL](4_rails_and_crossings/RK-HL_x2.stl) | **2** | 95 x 10 x 5 | 3 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Horizontal Left Approach Tail (94.68 mm) |
| [RK-HB](4_rails_and_crossings/RK-HB_x2.stl) | **2** | 187 x 10 x 5 | 6 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Horizontal Bay-to-Bay Span (187.50 mm) |
| [RK-HR-1](4_rails_and_crossings/RK-HR-1_x2.stl) | **2** | 131 x 10 x 5 | 4 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Horizontal Right Overhang 1/2 (131.35 mm) |
| [RK-HR-2](4_rails_and_crossings/RK-HR-2_x2.stl) | **2** | 133 x 10 x 5 | 4 | PETG · 0.12-0.15mm · 100% infill · Flat teeth +Z |  | In-Slot Rack: Horizontal Right Overhang 2/2 (133.13 mm) |

