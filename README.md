# RackLift v5: 3D Print Package

Hi! Thanks for taking a look at our print files. We're **Invera Data Lab**, a student robotics team from the Department of Physics, University of Colombo. We're building **RackLift v5**, an autonomous warehouse robot that climbs vertical aluminum rails and carries real loads on a small cantilevered forklift.

This repo has every 3D-printed part of the robot: **57 unique parts, 91 pieces total, roughly 2.1 kg of PETG** (net part weight estimate, not counting brims, supports, or purge).

- **For a quote or batch setup:** [`print_list.csv`](print_list.csv) lists every file, quantity, bounding box, estimated weight, orientation, and setting in one spreadsheet.
- **Units & quantities:** All STLs are in **millimetres** (print at **100% scale**, please don't resize). The `_x2` or `_x4` at the end of a filename is the number of pieces we need.
- **Part numbers:** Most parts have their ID engraved right onto the model (like `P01-B01` or `R46A-B01`), so it's easy to tell pieces apart after printing.
- **Questions while slicing?** If anything looks odd in your slicer (an overhang, a tight clearance, or a bed-fit question), please message us before hitting print. We'd always rather check first than waste your filament and machine time.

---

## Please Read First: Strength & Durability Over Speed

These are working, **load-bearing mechanical parts**, not display models. When the robot climbs, these housings, gears, brackets, and fork tines carry the full weight of the robot plus payload, handle continuous motor torque and gear load, and sit close to warm motors and electronics.

Because of that, **please skip fast, draft, "sport", or "ludicrous" print profiles.** High-speed PETG prints often look smooth on the outside, but pushing speed too high or blasting too much cooling fan stops the layers from fusing properly. Once a rushed part sees real climbing or lifting loads, it will crack or split right along the layer lines. Printing slower and hot enough for solid layer bonding is what makes these parts actually survive.

---

## 1. Material & Drying PETG Before Printing

PETG is great for structural robot parts, but it needs dry filament and a clean setup to print strongly without stringing:

- **Use fresh, good-brand PETG only.** Please don't substitute PLA (it snaps suddenly under shock loads and softens near warm motors) or unknown recycled blends.
- **Dry the spool before starting:** PETG absorbs moisture from the air very quickly. Even a brand-new vacuum-sealed roll often arrives slightly damp, especially in humid weather. Wet PETG causes heavy stringing, oozed blobs inside bearing pockets and gear teeth, popping noises during extrusion, rough overhangs, and noticeably weaker layer bonding.
- **Drying target:** **60–65 °C for 4–6 hours** in a filament dryer or food dehydrator, and ideally print straight out of a dry box or active dryer.
- **Keeping holes and gear teeth string-free:** Along with dry filament, wipe any PETG buildup off the nozzle tip before long prints and enable **Avoid crossing walls / perimeters** (combing) in your slicer so travel moves stay inside the part instead of dragging cobwebs across screw holes, bearing seats, or gear teeth.

---

## 2. Used to Printing PLA? Key Adjustments for PETG

Many print shops run PLA every day, and PETG behaves differently enough that normal PLA habits can quietly ruin a structural PETG print. If you already print PETG regularly, you know the drill. If you're switching over from a PLA workflow for this job, please make sure these adjustments are dialed in:

- **Turn the part cooling fan way down (`30–50%`, not `100%`):** PLA loves `100%` cooling fan, but running full fan on PETG makes parts look neat outside while destroying layer-to-layer fusion so they snap under load. Only ramp the fan up (`80–100%`) for bridges and support interfaces.
- **Don't squish the first layer like PLA:** PLA likes a tight, squished first layer. PETG is sticky, so running the nozzle too close makes it curl onto the nozzle tip and drop charred globs onto the print later (and creates heavy elephant's foot). Raise your Z-offset slightly (roughly **`+0.03` to `+0.05 mm`** higher than PLA) so the first layer lays down smoothly without plowing.
- **Protect smooth beds and let parts cool:** Unlike PLA, hot PETG can bond permanently to bare glass or smooth PEI and rip chunks out of the bed. Use **textured PEI**, or apply a thin coat of **glue stick** on smooth PEI/glass as a release barrier, and wait for the bed to cool before removing flat parts so they don't bend while warm.
- **Give supports extra clearance:** PLA supports snap off at `0.15–0.20 mm` Z-gap, while PETG welds itself to supports at PLA gaps and scars mating surfaces. Use **`0.25 mm` top/bottom Z-distance**, **`0.8 mm` XY-distance**, 2 interface layers, and **100% fan on support interfaces**.
- **Slow down and keep retraction gentle:** PETG flows thicker and stickier than PLA. Slowing outer walls to `~35 mm/s` prevents under-extrusion and keeps bores round, and avoiding overly long or aggressive retraction helps prevent heat-creep clogs in the hotend.
- **Hotend check & honesty upfront:** Make sure your printer comfortably holds **`240–245 °C`** cleanly for multi-hour runs (an all-metal or well-maintained hotend). We'll verify layer bonding, stringing, and fit together on the small `22 g` test plate first. If your shop mainly handles PLA and isn't set up for PETG right now, just let us know upfront, no problem at all!

---

## 3. Print the Bearing Fit Test Plate First (`0_test_first`)

Before running the full batch, please print **[`0_test_first/TEST-BEARING_x1.stl`](0_test_first/TEST-BEARING_x1.stl)** (about 22 g) using the **exact same dried PETG spool, nozzle, and profile** you plan to use for everything else.

- It has test pockets for all four ball-bearing sizes used in the robot (`683`, `623`, `688`, `608`), with three tightness steps marked **`-`**, **`0`**, and **`+`** (`-0.1 / 0 / +0.1 mm` on the diameter).
- **Please leave the 6 tiny ribs inside every bearing hole intact.** Every bearing bore in our design has six small crush ribs molded around the inside wall. They are intentional: they grip the bearing firmly with a thumb push (no glue needed) and stop it from wobbling or spinning loose. Don't sand, drill, or scrape them out.
- Once the test plate is off the bed, send us a quick close-up photo and let us test-fit our bearings in it before starting the full batch. That keeps everyone from burning filament on parts that turn out too tight, too loose, or under-bonded.

---

## 4. Recommended Print Settings (Tested Baseline)

Unless a part in the tables below calls for finer layers or solid infill, please use these settings as your baseline. Treat the wall counts and infill percentages as **minimums**: a little stronger is always welcome, lighter is not.

| Setting | Recommended Value | Why it matters |
|---|---|---|
| **Nozzle** | `0.4 mm` | Matches our gear tooth profiles, crush ribs, and wall thicknesses |
| **Layer height** | **`0.20 mm`** default (`0.15 mm` or `0.12–0.15 mm` where noted) | Strong bonding with clean detail; please avoid `0.28 mm` draft layers |
| **Walls / Perimeters** | **`4 walls` minimum** (`5 walls` on `R50`, `R51`, `R52`, `R57`) | Walls carry most of the bending, torsion, and screw-clamping loads |
| **Top / Bottom layers** | **`5 top / 5 bottom`** minimum | Keeps flat mounting faces stiff under bolt tension |
| **Infill** | **`40–50% gyroid`** structural, **`100% solid`** gears/racks/spacers/thin fork rails, `25–30%` light covers | Gyroid gives even strength in all directions without weak planes |
| **Nozzle & Bed temp** | **`240–245 °C` nozzle**, **`75–80 °C` bed** | Hot enough for solid PETG inter-layer fusion without burning |
| **Build plate & Z-offset** | Textured PEI (or smooth PEI / glass **with** glue stick); Z-offset `+0.03–0.05 mm` above PLA | Prevents nozzle blobs and stops PETG from welding permanently to smooth beds |
| **Part cooling & room air** | **`30–50%` fan** (`80–100%` only on bridges & support interfaces); avoid cold AC draughts | Too much fan or cold air weakens layer fusion and lifts corners |
| **Print speeds & accel** | Outer wall **`~35 mm/s`**, inner **`~55 mm/s`**, infill **`~70 mm/s`**, top **`~40 mm/s`**, first layer **`20 mm/s`**, overhangs/bridges **`25 mm/s`**, accel **`~1800 mm/s²`** | Slower extrusion gives PETG time to bond and keeps holes & gears accurate |
| **Flow & Elephant-foot comp** | Calibrated flow (`20 mm` cube = `20.0 ± 0.1 mm`) + **`0.15 mm` elephant-foot compensation** | Stops bottom-layer squish from binding gear teeth, holes, or rail grooves |
| **Brim** | **`5 mm` outer brim** (especially on tall pods, narrow racks, and gears) | Keeps corners flat and prevents warping on longer runs |
| **Supports** | **Organic / tree supports, build plate only** (`~40°` threshold, `0.25 mm` Z-gap, `0.8 mm` XY-gap, 2 interface layers) | Breaks away cleanly; keep supports out of bearing holes and sliding grooves |
| **Z-seam & Surface** | Place seam on a non-mating outer corner; **fuzzy skin OFF** everywhere | Keeps bearing seats, gear teeth, and sliding tracks smooth |

---

## 5. Watch-Outs on Specific Parts

A few parts in this package are worth checking closely before you slice:

1. **Long fork tines (`R51` & `R52`, 272 mm long):** Each blade is `272 × 12 × 8 mm`. On a standard **220 × 220 mm bed**, rotate them **45° diagonally** and they fit flat as one continuous solid piece with room to spare (you can even fit `R51` and `R52` side-by-side in one run). On a 300+ mm bed they fit straight. **Please never cut and glue them**, as they carry cantilevered payload.
2. **Gears (`P05`, `P06`, `P11`, `R54`, `R55`):** Print every gear **flat on the bed** at **100% infill** with slow outer walls and zero stringing between teeth. Quick heads-up: **`P06` and the small retainer `RET` stand upright in the raw STL**, so lay them flat before slicing so the teeth print in XY.
3. **Rack strips (`XP-RCK` and all `RK-*` parts):** Print **flat on the bed with the teeth facing up (`+Z`)** at **`0.12–0.15 mm` layers** and **100% infill**. Since the tooth slopes are built up vertically in Z, finer layers keep the teeth smooth so the climb pinion meshes cleanly without chattering.
4. **Sliding forklift assembly (`R47`, `R48`, `R50`, `R51`, `R52`, `R57-LEFT`, `R57-RIGHT`):** These seven parts interlock and slide along tight 55° linear rails. Please print the whole group on the **same printer, same PETG roll, and same flow + 0.15 mm elephant-foot setup**, and do the same for all meshing gears and racks so tolerances match across parts.
5. **Orientations:** Please follow the orientation listed in the tables below. Each one puts the layer lines in the strong load direction and keeps bearing bores clean. Where no orientation is listed, put the largest flat face on the bed and double-check that bearing pockets and sliding channels stay free of supports.

---

## 6. Finishing, Packing & Quick Quality Check

- **One solid piece per file:** Please don't split parts, glue broken pieces back together, or patch cracks.
- **Please don't drill, sand, ream, or heat-fix tight holes or bearing ribs.** If a bore or rail feels tight on the test plate or first piece, just tell us and we'll adjust the CAD file instead of weakening the part.
- **Clean-up & sorting:** Trim brims cleanly, remove tree supports without gouging mating faces, pull out any stray wisps from holes or gear teeth, and pack finished pieces grouped by folder or their engraved part ID.
- **Quick check before handover:** Flat bases (no warped corners), solid walls with no under-extrusion gaps or layer splitting, crisp gear teeth and sliding grooves, and all 6 internal bearing ribs intact.

---

## Test plate (`0_test_first`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [TEST-BEARING](0_test_first/TEST-BEARING_x1.stl) | **1** | 92 x 83 x 5 | 22 | PETG · 0.2mm · 4 walls · 40% gyroid | flat (text facing up) | Bearing fit test plate (print first) |

## Swivel legs (`1_legs`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [P01](1_legs/P01_x2.stl) | **2** | 105 x 88 x 67 | 47 | PETG · 0.2mm · 4 walls · 40% gyroid · Tree supports · 5 mm brim | deck down, tree supports | Swivel Carriage Pod (40T gear is now P11) |
| [P11](1_legs/P11_x2.stl) | **2** | 52 x 52 x 8 | 12 | PETG · 0.2mm · 4 walls · 100% infill · 5 mm brim · no supports | flat (engraved face up) | 40T Swivel Gear (separate print) |
| [P01-RET](1_legs/P01-RET_x2.stl) | **2** | 22 x 22 x 6 | 2 | PETG · 0.2mm · 100% infill |  | Bottom 608ZZ Retaining & Sealing Ring (Ø21.8 × Ø14.0 × 5.9 mm) |
| [P02](1_legs/P02_x2.stl) | **2** | 88 x 50 x 35 | 22 | PETG · 0.2mm · 4 walls · 40% gyroid | flat back face down | Motor Can Cap (Removable +Y) |
| [P03](1_legs/P03_x2.stl) | **2** | 52 x 26 x 24 | 8 | PETG · 0.2mm · 4 walls · 40% gyroid | front plate down | Pinion Cover (623ZZ Outboard Housing) |
| [P04](1_legs/P04_x2.stl) | **2** | 89 x 55 x 38 | 61 | PETG · 0.2mm · 4 walls · 40% gyroid | top plate down | Fixed Body Mount (Servo Cage + Top M8 Boss) |
| [P04-SP1](1_legs/P04-SP1_x2.stl) | **2** | 12 x 12 x 12 | 1 | PETG · 0.15mm · 100% infill |  | Swivel Axle Bottom Spacer (Ø12 OD × Ø8.10 ID × 12.0 mm) |
| [P04-SP2](1_legs/P04-SP2_x2.stl) | **2** | 12 x 12 x 4 | 0 | PETG · 0.15mm · 100% infill |  | Swivel Axle Middle Spacer (Ø12 OD × Ø8.10 ID × 4.5 mm) |
| [P04-SP3](1_legs/P04-SP3_x2.stl) | **2** | 12 x 12 x 2 | 0 | PETG · 0.15mm · 100% infill |  | Swivel Axle Top Spacer (Ø12 OD × Ø8.10 ID × 1.5 mm) |
| [P05](1_legs/P05_x2.stl) | **2** | 27 x 27 x 8 | 4 | PETG · 0.15mm · 100% infill | flat | 20T Swivel Servo Gear |
| [P06](1_legs/P06_x2.stl) | **2** | 24 x 24 x 10 | 3 | PETG · 0.15mm · 100% infill | flat (lay flat from upright STL) | 14T Climb Pinion Gear |
| [RET](1_legs/RET_x2.stl) | **2** | 10 x 10 x 3 | 0 | PETG · 0.15mm · 100% infill | flat (lay flat from upright STL) | Pinion Shaft Retainer Collar |
| [P08-UP](1_legs/P08-UP_x1.stl) | **1** | 35 x 30 x 28 | 8 | PETG · 0.15-0.2mm · 4 walls |  | Crossing 49E Hall Sensor Bracket, upper leg H1 |
| [P08-LO](1_legs/P08-LO_x1.stl) | **1** | 35 x 30 x 28 | 8 | PETG · 0.15-0.2mm · 4 walls |  | Crossing 49E Hall Sensor Bracket, lower leg H2 (mirrored) |
| [XP-LCM](1_legs/XP-LCM_x4.stl) | **4** | 37 x 28 x 25 | 8 | PETG · 4 walls · 50% gyroid |  | Pod Center-Presence Deadbolt Trigger Cam (20° Ramps) |

## Forklift (`2_forklift`)

| ID | Pieces | Size (mm) | g each | Settings | Orientation | Part |
|---|---|---|---|---|---|---|
| [R46A](2_forklift/R46A_x1.stl) | **1** | 180 x 175 x 32 | 240 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Front Forklift Sloped Deck, Skid Channels & 7mm Stop Wall |
| [R46B](2_forklift/R46B_x1.stl) | **1** | 105 x 97 x 47 | 165 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Bolt-On Rear 17HS4401 Motor, KP08 & Rack-Tail Housing |
| [R47](2_forklift/R47_x1.stl) | **1** | 167 x 46 x 8 | 24 | PETG · 0.2mm · 4 walls · 100% infill | flat | Fixed Base Guide Rail + Solid Rack (Left) |
| [R48](2_forklift/R48_x1.stl) | **1** | 167 x 46 x 8 | 24 | PETG · 0.2mm · 4 walls · 100% infill | flat | Fixed Base Guide Rail + Solid Rack (Right) |
| [R50](2_forklift/R50_x1.stl) | **1** | 162 x 107 x 14 | 24 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot comp 0.15mm |  | Stage-1 55° MGN Linear-Rail H-Carriage (+120 mm) |
| [R51](2_forklift/R51_x1.stl) | **1** | 272 x 12 x 8 | 14 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot comp 0.15mm | flat (45° diagonal on 220×220 bed) | Stage-2 Fork Tine + 55° MGN Carriage & Tail Hook (L) |
| [R52](2_forklift/R52_x1.stl) | **1** | 272 x 12 x 8 | 14 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot comp 0.15mm | flat (45° diagonal on 220×220 bed) | Stage-2 Fork Tine + 55° MGN Carriage & Tail Hook (R) |
| [R53](2_forklift/R53_x1.stl) | **1** | 78 x 72 x 19 | 38 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Removable Under-Tray Rear Cantilever Tie Plate |
| [R54](2_forklift/R54_x1.stl) | **1** | 18 x 18 x 3 | 1 | PETG · 0.15-0.2mm · 100% infill | flat | 16T MOD=1.0 Spur Pinion (Left, 683ZZ Hub) |
| [R55](2_forklift/R55_x1.stl) | **1** | 18 x 18 x 3 | 1 | PETG · 0.15-0.2mm · 100% infill | flat | 16T MOD=1.0 Spur Pinion (Right, 683ZZ Hub) |
| [R56](2_forklift/R56_x1.stl) | **1** | 109 x 101 x 13 | 39 | PETG · 0.2mm · 4 walls · 40% gyroid |  | Screwed Top Motor & Fork-Tail Enclosure + Seam Bridge Lid |
| [R57-LEFT](2_forklift/R57-LEFT_x1.stl) | **1** | 167 x 8 x 6 | 9 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot comp 0.15mm |  | Screwed 55° MGN/T-Slot Linear Hold-Down Guide Rails |
| [R57-RIGHT](2_forklift/R57-RIGHT_x1.stl) | **1** | 167 x 8 x 6 | 9 | PETG · 0.15mm · 5 walls · 100% infill · elephant-foot comp 0.15mm |  | Screwed 55° MGN/T-Slot Linear Hold-Down Guide Rails |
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
| [XP-RCK](4_rails_and_crossings/XP-RCK_x4.stl) | **4** | 169 x 10 x 5 | 6 | PETG · 0.15mm · 100% infill | flat, teeth up (+Z) | Turntable Movable Rack Segment |
| [XP-LBK](4_rails_and_crossings/XP-LBK_x4.stl) | **4** | 66 x 57 x 12 | 4 | PETG · 4 walls · 50% gyroid |  | Crossing Center-Presence Deadbolt Guide & Anti-Wobble Bracket |
| [XP-LRC](4_rails_and_crossings/XP-LRC_x4.stl) | **4** | 45 x 44 x 16 | 2 | PETG · 4 walls · 100% infill |  | Crossing Center-Presence Seesaw Rocker Lever (1:1.33) |
| [RK-VMB](4_rails_and_crossings/RK-VMB_x2.stl) | **2** | 70 x 10 x 5 | 2 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Vertical Middle Bridge (69.69 mm) |
| [RK-VUP-1](4_rails_and_crossings/RK-VUP-1_x2.stl) | **2** | 169 x 10 x 5 | 6 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Vertical Climb Start (169.05 mm) |
| [RK-VUP-2](4_rails_and_crossings/RK-VUP-2_x4.stl) | **4** | 169 x 10 x 5 | 6 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Vertical Climb 36P Mid Strip (169.45 mm) |
| [RK-VUP-3](4_rails_and_crossings/RK-VUP-3_x2.stl) | **2** | 156 x 10 x 5 | 5 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Vertical Climb Top Cap (155.81 mm) |
| [RK-HL](4_rails_and_crossings/RK-HL_x2.stl) | **2** | 95 x 10 x 5 | 3 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Horizontal Left Approach Tail (94.68 mm) |
| [RK-HB](4_rails_and_crossings/RK-HB_x2.stl) | **2** | 187 x 10 x 5 | 6 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Horizontal Bay-to-Bay Span (187.50 mm) |
| [RK-HR-1](4_rails_and_crossings/RK-HR-1_x2.stl) | **2** | 131 x 10 x 5 | 4 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Horizontal Right Overhang 1/2 (131.35 mm) |
| [RK-HR-2](4_rails_and_crossings/RK-HR-2_x2.stl) | **2** | 133 x 10 x 5 | 4 | PETG · 0.12-0.15mm · 100% infill | flat, teeth up (+Z) | In-Slot Rack: Horizontal Right Overhang 2/2 (133.13 mm) |
