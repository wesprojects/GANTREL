# GANTREL

The robot customizer for Gantrel, a small two-legged robot on wheels: pick a design, recolor any part, choose the top cover, and save or share your design.

---

## Usage

Open `index.html` in a browser. The whole robot is already on screen and ready to customize.

1. Pick a design on the left, in the PICK A DESIGN list: START NEW (a plain gray starting point) or one of the 15 ready-made designs. Each card shows a small picture of the robot in that design.
2. Tap any part of the robot to give it its own color. The first change makes the design your own; BACK TO ORIGINAL drops your changes and returns to the design you started from.
3. Name your design, save it as a small file, or save a picture of it. SURPRISE ME picks a random design.

## Overview

GANTREL shows a 3D model of the robot and repaints it as you choose. The list has START NEW and 15 designs: Fire Truck, Ice, Hazard, Ember, Harbor, Panda, Tree Frog, Sunset, Orbiter, Arcade, Ladybug, Circuit, Watermelon, Rev Limit and Blackout. Tapping a part opens its colors; picking one starts your own design, which you can name, save as a small file, open again later and share. Everything runs in the browser; nothing is uploaded. The page makes no network requests: it is one self-contained file and uses your system's fonts.

The robot on screen is drawn by the app itself, in code, from outlines, turned profiles and hole positions taken from the robot's CAD. The printed parts carry their real mounting features (pockets, pilots, screw holes) and the fasteners are drawn in place at real size, so the picture can be used to see where things go. It is still a drawing, not the part files: what is simplified or not sourced is listed under "Real parts in place" below.

**Option A test body (2026-12-11).** The robot is drawn with the option A test body: the side panels, legs and wheels sit 6.15 mm further out a side, so the wheels are 12.3 mm further apart (tire center planes 123.5 mm apart, was 111.2; 160.8 mm over the wheel rings, was 148.5), the hips are 1.64 mm lower (hip axis Z 61.77), two Feetech STS3215 hip servos stand back to back in a printed cradle (build 2026-12-11.13) that takes the place of BodyBase and MotorBase, the bottom panel is one wider plate and the side panels are the option A panels (build 2026-12-11.12), each thigh is one piece (build 2026-12-11.10) instead of a thigh and a thigh cover, and the calves are build 2026-12-11.6 (motor holes two on the 16 mm circle and two on the 19 mm circle, four M2.5 motor screws a side). The top deck, the top shell and the clear cover are not redesigned for the wider body yet: they are drawn as before, narrower than the body. The page says so in one line under the robot (with a DETAILS button that unfolds a short summary), in one line in the deck and top cover color trays, and in full in the PRINT FILES drawer. The print files list the body and legs as drawn (see "Print files"): the cradle, the bottom panel and side panels of the test builds, the one-piece thighs and the calves 2026-12-11.6; MotorBase and the two-piece thighs are not parts of this body and are not printed. The one-piece thigh is the Upper legs part: it is drawn in the color the designs gave the thigh cover (the upper leg part the robot showed before), so every design keeps its look, and that one color is the color its two files are plated in. The deck plate, the top shell and the FuseClip are still the files of the robot as built. The floor is drawn at the tire bottom (Z -1.64 with the lower hips).

## The customizer

| Area | What it does |
|---|---|
| **PICK A DESIGN** | START NEW and 15 ready-made designs, one list. Each design colors every part group. A phone shows the cards in a row you can swipe. |
| **The robot** | Drag to turn, scroll to zoom. Hover to see a part's name, tap to recolor it. 3/4, side, front and top views, slow spin, and TAKE APART to pull the parts apart. |
| **Part colors** | Each part offers the colors of its material. ADD A COLOR adds your own color with a name. On a phone the color tray scrolls inside the view, with its title and DONE always in sight. |
| **TOP COVER** | PRINTED (the top shell) or CLEAR (a clear cover in clear, smoke, amber, blue or green tint with the electronics showing through). |
| **Wheel rings** | One ring style, **Star**, so there is nothing to choose. An info line gives the build, mass, minimum safety factor (3.00, with a note that it holds with ISO 7089 M3 steel washers, 7 mm), material and print position. The ring keeps its own color through the Wheel rings part color. |
| **Design** | SURPRISE ME for a random design, SAVE DESIGN and OPEN DESIGN for a small JSON file, SAVE PICTURE for a PNG of the robot, BACK TO ORIGINAL to drop your own colors. |

Top deck: the color tray of the top deck (and the print files) carries a notice, see "Open items" below.

## Top cover fastening

One robot has one standoff height, and the two covers' own CAD files do not agree. The app draws each cover with the stack named below and says so on screen (color tray of the top shell, print drawer).

| Cover | Stack drawn | Status |
|---|---|---|
| **PRINTED** TopShellRaised 2026-12-06.1 | 16 mm male-female standoff on the front column axis (top Z 92.01), D8 washer, the shell lug floating on a D4 x 4 spacer, D8 washer, M2x8 | As built |
| **CLEAR** cover 2026-12-10.32 | As its own CAD says: 18 mm standoff 0.5 mm further to the front (top Z 94.01), M2x4 on the cover ledge, a washer advised | **Conflict:** does not fit the 16 mm standoffs as built. Fitting it means changing both standoffs and screws, or a new cover build |

FULL SHELL (a printed shell over the whole top of the body) is not in this release; it comes back later, once its fastening matches the standoffs as built.

## Clear top cover

The clear cover is a concept: a clear PETG sheet, 0.75 mm, vacuum formed over a 3D-printed or CNC-cut mold, using a vacuum pump or a vacuum made from shop air. It takes the place of the printed top shell. It is not yet fitted to the robot as built (see the table above) and not yet matched to the wider option A body: its edge is 4.15 mm inside the side panels, so it no longer rests on the side panel tops. The cover and its mold are modeled as build 2026-12-10.32 (ClearCover and CoverMold, STL and STEP); they are not included here. Print the mold and vacuum form the sheet over it. While CLEAR is chosen the print files leave the printed top shell (TopShellRaised) out of the plates.

## Wheel ring (Star)

The wheel ring has one style, **Star** (build 2026-12-10.48). It is drawn in the robot, prints from its own STL in ABS, face down, no supports, and its minimum safety factor is **3.00** in the 3D case where all six washers slip (hand calculation: 3.03). It is fastened with **ISO 7089 M3 steel washers (3.2 x 7 x 0.5)** under the M3x16 ISO 4762 screw heads. The ring has six D3.4 holes on the D26 circle, the bore, the underside against the hub and the tire bead. The old hub clamp ring inside the hub file is no longer printed.

| Style | Build | Mass | What it is |
|---|---|---|---|
| **STAR** | 2026-12-10.48 | 11.28 g | six spokes, one screw on each; six deep V windows between them, open at the rim |

The ring is drawn by the app from its dimensions (turned outline, trough depth table, wall slopes, hole circle), 1,320 triangles per ring; no mesh is copied. Checked against the Star STL, sampled both ways: bounding box within 0.08 mm, mean surface distance 0.07 mm, worst point 0.32 mm, none over 0.5 mm. Not drawn exactly: the hidden underside is simplified (flat plane at 96.52 instead of the 96.2 land and relief, three-facet fillet), the skirt and bore are 36-sided (18 before 2026-12-11), and the trough walls are straight between the sampled rings.

The ring's face plane is 1.65 mm further out than the old clamp ring's (|Y| 74.25 instead of 72.6), so the robot is 3.3 mm wider (148.5 over the rings on the present body; 160.8 on the option A body) and the ring screws stand on the new face: M3x16 ISO 4762 with an ISO 7089 M3 steel washer (drawn 7 x 0.5, flat on the ring face, clear of the Star windows), the drawn thread 1.5 mm longer so its tip stays in the heat-set insert. The take-apart offset of the rings, screws and inserts is unchanged.

**Print files:** the ring group asks for `Ring_2026-12-10.48_Star.stl` twice instead of the ring in the hub file.

**Design files and the ring style.** While Star is the only style, a saved design file does not name a ring style. OPEN DESIGN still accepts an optional `"rim": "star"`; any other value is refused, and a file without it opens as Star. Because the saved file has only the keys THEMEMAKER's own theme files have, THEMEMAKER opens designs saved here, and Gantrel opens THEMEMAKER's files.

## Print files

PRINT FILES, at the top right, is the second step for people who print the robot. It turns the design into one-color-per-plate 3MF files with print settings. It is the browser version of the project's command-line plate tool, and given the same files and settings it writes the same plates; `PRINT_SETTINGS.md` adds one line naming the bed and writes design names as code.

| Tab | What it does |
|---|---|
| **FILES** | Load your own STL files: choose files, choose a folder, or drop either on the page. Matches them to the part groups by name, shows what is missing and lets you assign the rest by hand. |
| **PARTS** | Mark groups already printed, set copies for spares, see each group's size and weight. |
| **BED** | Presets for Bambu Lab P1S / P2S / X1, FlashForge Adventurer 5M, Prusa MK4, Creality Ender-3, or custom. Edge margin, part gap, millimeters or inches. |
| **PRINT** | Nozzle, bed, part fan and speed per material. Spool size and density per color. |
| **OUT** | Build number, plate list with parts and grams, spool use, downloads. |

**Matching**
- Names compared without case, spaces, underscores or hyphens
- A file with exactly the expected name is used first, even when a newer build of the same part is also loaded
- A different build number of the same part matches when no file has the expected name (`DeckPlate_2026-12-07.1.stl` stands in for `DeckPlate_2026-12-05.8_ACCEPTED.stl`, and the file's line says so); among several such files the newest build is used. This also holds for an older build: check the "stands in" note before printing
- The cradle, the thighs and the calves each have a second file, `<name>_PRINT_with_supports.stl`: the same part with its modeled break-away supports. Either file fills the part's slot; the one with supports is used first when both are loaded
- Builds marked FAILED or SUPERSEDED are never picked on their own; assign them by hand if you mean it
- The hub file is split into connected shells; the hub and its support tube stay together (the clamp ring in that file is not printed any more: the Star ring replaces it)

**Plates**
- One color per plate; hubs one per plate
- Parts packed in rows, deepest footprint first, and centered in the usable area
- A part that only fits turned 90 degrees is turned, with a warning
- Spool check refuses any color that needs more than one spool, estimate plus 15 % waste
- 3D view of every plate, or one, in the design's colors; top view with the usable area marked

**Output**
- One ZIP with every plate and `PRINT_SETTINGS.md`, or a single plate
- Core-spec 3MF: meshes, positions and one display color. No slicer settings, no vendor metadata
- Files named `build_Pnn_material_color_groups.3mf`, build number checked as `YYYY-MM-DD.N`
- `PRINT_SETTINGS.md` repeats the deck plate notice below next to the DeckPlate line

**Tires**
- The two Trail 54 tires are TPU 95A and are printed separately, not on these plates: 2 x `Tire_TPU95A_Trail54_Hub2026-12-08.1_2026-12-09.10.stl` with its bead modifier `Tire_Trail54_2026-12-09.10_bead_modifier.stl`. The drawer says so in its messages and in PARTS.

## Checks

Design files are schema-checked: known part groups only, colors as `#RRGGBB`, names and lengths capped. STL files are size-, triangle- and coordinate-checked on load, binary or ASCII; NaN, infinite and malformed files are rejected and listed. Limits, set from the robot's own part files (the largest has 95,906 triangles): 50 MB and 300,000 triangles per file, 200 MB and 1,500,000 triangles for all files together, 1,000,000 triangles in the plates after copies (the full robot is about 590,000), 200 files, 64 shells in a hub file. Export stays blocked until every part group is loaded or marked printed, the spool check passes and the build number is valid.

## Notes

No part files are included. GANTREL neither contains nor downloads any part file: the robot on screen is drawn in code from outlines and dimensions, and for print files you load your own STL files.

The structural parts are PETG-CF in black and gray; the accent parts are ABS in eight colors. Your design choice is remembered in this browser; nothing else is stored. A saved design file holds the part colors and added colors; the top cover choice stays in the browser. Design files use the same format as THEMEMAKER theme files, so each app opens the other's.

The robot is Micro-Wheeled_leg-Robot by Mu Shibo with Li Yufeng, via NavBot-EN01.

Weights are 100 % infill estimates for comparing designs, not a substitute for slicing. Set slicer settings per plate from `PRINT_SETTINGS.md`; a 3MF cannot carry them in a way every slicer reads.

## Parts that are not printed

The motors, the hip servos, the circuit boards, the battery, the tires, the fasteners and the metal parts are drawn in fixed colors and are never part of a design or the print files. The wheel motor is drawn as the KH866 2208 at its CAD size. The hip servos are the Feetech STS3215 (case 45.22 x 24.72, output 10.11 from the front end), drawn in layers from the maker's STEP, with the stock metal horn (D19.96 x 1.75, 3.0 overall) on each. The circuit boards are drawn as green PCBs from each maker's own drawing or board files where one exists (SimpleFOC Mini, the Pololu regulators and power switch, the Adafruit AS5600); the GY-521 and ESP32 boards have no maker drawing and are drawn from seller listings and photos. The battery and the fuse holder are placeholders at the sizes in the robot's CAD. TAKE APART shows them all; each piece moves with the part that holds it.

## Open items

**Print files of the option A body.** The part groups are the parts drawn:

| Part group | Files |
|---|---|
| Cradle (BodyBase) | `Cradle_BodyBase_optionA_TEST_2026-12-11.13.stl` or `..._PRINT_with_supports.stl` |
| Bottom panel | `BottomPanel_optionA_TEST_2026-12-11.12.stl` |
| Side panels L/R | `SidePanel_L_optionA_TEST_2026-12-11.12.stl`, `SidePanel_R_optionA_TEST_2026-12-11.12.stl` |
| Thighs L/R (the Upper legs color) | `Thigh_OnePiece_L_2026-12-11.10.stl`, `Thigh_OnePiece_R_2026-12-11.10.stl`, or their `..._PRINT_with_supports.stl` files |
| Calves v2 L/R | `Calf_L_v2_2026-12-11.6.stl`, `Calf_R_v2_2026-12-11.6.stl`, or their `..._PRINT_with_supports.stl` files |

They are sliced at 0.2 mm layers, 5 walls, 5 top / 5 bottom, 60 % gyroid, slicer supports off; for the cradle, thighs and calves print the file with supports. MotorBase and the two-piece thighs (Thigh, Thigh cover) are not part groups any more. A saved design file still names a color for them, so files saved earlier open as before; those two colors are not used. The rods, column covers, hubs, wheel rings, magnet holders, deck plate, top shell and FuseClip files are unchanged.

**Option A body, not yet matched.** The deck, top shell and clear cover keep their present size on the wider body (see Overview). Also open: the deck plate has no screws into this body (the cradle has no deck screw holes yet), the FuseClip is drawn in place with no screws (no holes for it on the new bottom panel), the top shell rest pads meet the cradle rails by about 0.37 mm, and the rod top pivot screw on the side panel is not yet designed for this body and not drawn (the cradle's front post now stands behind the pivot hole). The FuseClip has no fastening holes on bottom panel 2026-12-11.12. Screw lengths for the side panel, servo mount, horn and bottom panel screws are not sourced.

**Deck layout not final.** The three perfboards are drawn at their real sizes (PB_PWR 20.32 x 15.24, PB_SIG 25.40 x 12.70, PB_I2C 15.24 x 20.32) with their real parts. Where they go is not decided: the app shows one draft layout (PB_PWR and PB_SIG standing at the rear edge, PB_I2C on a carrier over the IMU) with draft supports. The placement is one table in the code (`DECK_SPOTS`; `DECK_LAYOUT` picks one).

**Driver board holes and the deck plate.** The two motor driver boards are drawn with the holes of the maker's drill file (20.955 x 19.939) but the printed deck plate (DeckPlate 2026-12-05.8) has its bosses on 20.0 x 21.0, 0.2 to 0.7 mm off per hole, so the boards cannot be screwed on as drawn. A new deck plate build is pending and waits for the deck layout, so do not print DeckPlate .8 for these boards. The app says so in the top deck color tray, in the PRINT FILES drawer, in `PRINT_SETTINGS.md` and in the two board names. Printing is not blocked.

## Real parts in place

Front = CAD +X = the app's FRONT button. The checks below were run on the project's own CAD with its own test scripts; those scripts, the CAD files and the pictures are not part of this repository, so the figures are stated here, not reproducible from it.

**Printed parts, checked against the CAD B-rep** (0.03 mm mesh and exact cylinder faces; "CAD surface off" = share of the CAD surface more than 0.5 mm from the drawing, before -> after; holes = worst distance from a CAD hole face to the drawing):

| Part | Box | CAD surface off | Largest | Holes | Drawn how |
|---|---|---|---|---|---|
| Cradle (option A, .13) | 0.00 | new: 0.0 % | 0.36 | 0.23 (vertical D1.6 pilots drawn square) | 17 layers of STEP sections across Y, both halves; front post reliefs R11.80 and R12.20 for the thigh hub ring |
| Bottom panel (option A) | 0.00 | new: 0.0 % | 0.06 | 0.06 | One 2.0 plate from its STEP section, holes and slots |
| Side panel L / R (option A) | 0.01 | new: 0.0 % | 0.26 | 0.05 | 3 layers of STEP sections: plate, countersink steps, servo boss pads; D23.80 hip opening |
| Hub 1 / 2 | 0.01 | 7.9 % -> 1.4 % | 0.51 | 0.08 | Turned profiles plus the real floor, bore, rotor-screw and insert holes |
| DeckPlate | 0.00 | 39 % -> 6.7 % | 3.5 | 0.23 (rear holes drawn 0.6 short) | Real 1.6 plate, ears with the R1.10 slot (X 26.65..27.45), driver bosses. Tray and ribs still simplified (the deck changes with the layout pick) |
| Thigh L / R, one piece (2026-12-11.10) | 0.01 | new: 0.0 % | 0.64 | 0.46 (knee bearing seat edge; D1.2 pilots 0.2) | 17 layers of STEP sections (hub ring, horn pocket, knee seat) |
| Calf L / R (2026-12-11.6) | 0.02 | 0.3 % | 0.84 | 0.81 (concave R1.0 fillets of the struts, which the layers do not draw; the four D3.0 motor holes 0.08) | 17 layers of sections of the build .6 STEP; motor holes two on the 16 mm and two on the 19 mm circle; D1.75 pilot by the LED on the R calf |
| FuseClip | 0.00 | 18 % -> 0.0 % | 0.30 | 0.06 | CAD sections, sloped wall; stands clear of the belly panel |
| TopShellRaised | 0.00 | 9.4 % -> 3.1 % | 0.93 | 0.08 | Lug core bottom at Z 92.81, D4.5 lug holes, D1.7 pilots |
| Star ring | 0.08 | mean 0.10 mm | 0.34 | 0.00 (holes D3.4 not sampled) | Drawn from its dimensions; checked against its STL |

Layered parts have hidden faces inside (between layers); they do not show and are not counted above. The leg parts (rods, calves, hubs, column covers, Star ring) are drawn as before and moved with the option A legs; they were checked against the present CAD moved the same way (6.15 out, 1.64 down) and their figures are unchanged.

**Fasteners and small parts drawn:** 12 wheel ring M3x16 + ISO 7089 M3 washers (7 x 0.5) and 12 heat-set inserts; 6 hub rotor M2x4 + washers; 8 motor-to-calf M2.5 (4 a side, calf 2026-12-11.6); 5 countersunk M2 side panel screws a side (3 into the cradle, 2 into the servo); 4 horn screws a side; 2 Column_2 standoffs; bottom panel screws and column nuts; deck ear washers; the cover stacks; 2 encoder magnets. Head and washer sizes are ISO / DIN standard sizes, not project data.

**Not sourced, flagged:**
- Leg cables are not drawn: no document gives a path through the leg (only the deck-edge corridors and the calf groove are described).
- Motor-to-calf screws: length (a D4.5 x 2.5 socket head is drawn, the head the calf .6 pockets are sized for). The 90 degrees between the motor's two hole pairs is assumed in calf .6, not measured. Thigh-to-flange screws: spec (drawn as M2x4 from the hole sizes). Servo horn center screw (M3 inferred) and the driver-board bolts are not drawn. Servo cable and connector: not drawn (placeholder windows in the case).
- The draft deck layout against the deck as printed: the rear rail and the standing boards touch the rear deck screw heads (0.2 to 1 mm), and one draft post stands on an old wall of DeckPlate .8. Shown, not hidden.

**Triangle limit: 80,000.** All drawn parts as built are 64,487 triangles at start (option A with calf .6, 2026-12-11; was 62,995 before option A); with the two Star rings built (the design cards need them, so this happens at start) 67,127. The parts of the cover that is not offered are not built at all (building them would bring the total to 77,811). The one-piece thighs are 6,903 triangles each. About 65,100 triangles are on screen at a time with one cover. Repeated screws share two low-polygon shapes and are merged into one triangle list per holder (173 draw calls with one cover).

**Shading (2026-12-11):** the robot's opaque parts are lit with crease-angle normals, made once when the page starts: faces that meet at less than 38 degrees share their corner normals, so turned and curved surfaces read round, while sharper edges stay sharp. Positions are unchanged. Round parts got more sides at the same time: tire 48 to 72, wheel motor 32 to 44, column covers 28 to 48, magnet holders 16 to 32, screw heads 8 to 12 and washers 10 to 16, Star ring bore and skirt 18 to 36 (about 5,300 triangles more on screen). The normals cost about 90 ms once at start on a desktop CPU (about 390 ms with the CPU 4x slower). Still stepped: the thighs, the cradle and the calves are stacks of flat sections at fixed levels, so their sloped and rounded faces show as steps; smoothing cannot remove a step. The printed-plate preview keeps flat shading.

Frame times, 60 frames each with the robot turning (option A build, 2026-12-11, measured before the calf of build .6 and its four motor screws a side added 346 triangles, and not measured again since: 65,921 triangles on screen, 160 draw calls; the build before it, measured the same day on the same machine, in brackets: 64,775 on screen, 173 draw calls):

| Median frame time, ms (p95) | Now, 66,781 triangles | x 2, 154,930 | x 4, 309,860 |
|---|---|---|---|
| GPU (GTX 1080), 1280 x 800 | 1.2 (1.4) [1.3 (2.1)] | 1.3 (1.6) [1.2 (1.6)] | 1.5 (1.9) [1.5 (1.9)] |
| GPU, phone-like 390 x 844, CPU 4x slower | 2.7 (3.3) [2.8 (3.9)] | 3.4 (4.0) [3.3 (3.9)] | 4.3 (5.0) [4.3 (5.1)] |
| No GPU (software WebGL), 1280 x 800 | 162 (178) [164 (172)] | 250 (263) [250 (265)] | 445 (486) [410 (455)] |
| No GPU, phone-like 390 x 844, CPU 4x slower | 140 (156) [132 (148)] | 231 (246) [218 (241)] | 423 (576) [401 (518)] |

With a GPU the frame time does not grow with the triangle count up to 310,000, so 80,000 keeps a smooth frame rate with more than three times headroom. Without a GPU the view runs at about 6 to 7 frames a second; each 10,000 triangles cost about 10 to 13 ms. Not measured: a real phone GPU (the GPU run used a desktop card with the CPU throttled).

**Left / right:** with Front = CAD +X, the part files and names ending in L are on the robot's RIGHT side (CAD +Z). File and part names are unchanged; the app shows the robot's true side in the part names ("Thigh, right (one piece)" is the part from the file ending in L, drawn at CAD +Z). Print file names are unchanged.
