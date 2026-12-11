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

The clear cover is a concept: a clear PETG sheet, 0.75 mm, vacuum formed over a 3D-printed or CNC-cut mold, using a vacuum pump or a vacuum made from shop air. It takes the place of the printed top shell and rests on both side panel tops. It is not yet fitted to the robot as built (see the table above). The cover and its mold are modeled as build 2026-12-10.32 (ClearCover and CoverMold, STL and STEP); they are not included here. Print the mold and vacuum form the sheet over it. While CLEAR is chosen the print files leave the printed top shell (TopShellRaised) out of the plates.

## Wheel ring (Star)

The wheel ring has one style, **Star** (build 2026-12-10.48). It is drawn in the robot, prints from its own STL in ABS, face down, no supports, and its minimum safety factor is **3.00** in the 3D case where all six washers slip (hand calculation: 3.03). It is fastened with **ISO 7089 M3 steel washers (3.2 x 7 x 0.5)** under the M3x16 ISO 4762 screw heads. The ring has six D3.4 holes on the D26 circle, the bore, the underside against the hub and the tire bead. The old hub clamp ring inside the hub file is no longer printed.

| Style | Build | Mass | What it is |
|---|---|---|---|
| **STAR** | 2026-12-10.48 | 11.28 g | six spokes, one screw on each; six deep V windows between them, open at the rim |

The ring is drawn by the app from its dimensions (turned outline, trough depth table, wall slopes, hole circle), 1,032 triangles per ring; no mesh is copied. Checked against the Star STL, sampled both ways: bounding box within 0.08 mm, mean surface distance 0.10 mm, worst point 0.34 mm, none over 0.5 mm. Not drawn exactly: the hidden underside is simplified (flat plane at 96.52 instead of the 96.2 land and relief, three-facet fillet), the skirt and bore are 18-sided, and the trough walls are straight between the sampled rings.

The ring's face plane is 1.65 mm further out than the old clamp ring's (|Y| 74.25 instead of 72.6), so the robot is 3.3 mm wider (148.5 over the rings) and the ring screws stand on the new face: M3x16 ISO 4762 with an ISO 7089 M3 steel washer (drawn 7 x 0.5, flat on the ring face, clear of the Star windows), the drawn thread 1.5 mm longer so its tip stays in the heat-set insert. The take-apart offset of the rings, screws and inserts is unchanged.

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
- A different build number of the same part matches (`DeckPlate_2026-12-07.1.stl` stands in for `DeckPlate_2026-12-05.8_ACCEPTED.stl`); the newest build wins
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

The motors, the hip servos, the circuit boards, the battery, the tires, the fasteners and the metal parts are drawn in fixed colors and are never part of a design or the print files. The wheel motor is drawn as the KH866 2208 and the hip servos as the Feetech STS3032 at their CAD sizes. The circuit boards are drawn as green PCBs from each maker's own drawing or board files where one exists (SimpleFOC Mini, the Pololu regulators and power switch, the Adafruit AS5600); the GY-521 and ESP32 boards have no maker drawing and are drawn from seller listings and photos. The battery and the fuse holder are placeholders at the sizes in the robot's CAD. TAKE APART shows them all; each piece moves with the part that holds it.

## Open items

**Deck layout not final.** The three perfboards are drawn at their real sizes (PB_PWR 20.32 x 15.24, PB_SIG 25.40 x 12.70, PB_I2C 15.24 x 20.32) with their real parts. Where they go is not decided: the app shows one draft layout (PB_PWR and PB_SIG standing at the rear edge, PB_I2C on a carrier over the IMU) with draft supports. The placement is one table in the code (`DECK_SPOTS`; `DECK_LAYOUT` picks one).

**Driver board holes and the deck plate.** The two motor driver boards are drawn with the holes of the maker's drill file (20.955 x 19.939) but the printed deck plate (DeckPlate 2026-12-05.8) has its bosses on 20.0 x 21.0, 0.2 to 0.7 mm off per hole, so the boards cannot be screwed on as drawn. A new deck plate build is pending and waits for the deck layout, so do not print DeckPlate .8 for these boards. The app says so in the top deck color tray, in the PRINT FILES drawer, in `PRINT_SETTINGS.md` and in the two board names. Printing is not blocked.

## Real parts in place

Front = CAD +X = the app's FRONT button. The checks below were run on the project's own CAD with its own test scripts; those scripts, the CAD files and the pictures are not part of this repository, so the figures are stated here, not reproducible from it.

**Printed parts, checked against the CAD B-rep** (0.03 mm mesh and exact cylinder faces; "CAD surface off" = share of the CAD surface more than 0.5 mm from the drawing, before -> after; holes = worst distance from a CAD hole face to the drawing):

| Part | Box | CAD surface off | Largest | Holes | Drawn how |
|---|---|---|---|---|---|
| BodyBase | 0.00 | 42.5 % -> 2.2 % | 2.1 | within 0.1 on its 14 axes | Five slabs of one CAD profile, ear pockets, drilled cross holes. Not drawn: three R3 reliefs in the lower rear chamfer, R1 pocket fillets |
| MotorBase | 0.00 | 15.3 % -> 0.0 % | 0.09 | 0.09 | CAD plan outline, shaft openings through the 2.75 plate, ear pilots, three D2.3 holes |
| Hub 1 / 2 | 0.01 | 7.9 % -> 1.4 % | 0.51 | 0.08 | Turned profiles plus the real floor, bore, rotor-screw and insert holes |
| DeckPlate | 0.00 | 39 % -> 6.7 % | 3.5 | 0.23 (rear holes drawn 0.6 short) | Real 1.6 plate, ears with the R1.10 slot (X 26.65..27.45), driver bosses. Tray and ribs still simplified (the deck changes with the layout pick) |
| Thigh cover L / R | 0.02 | 51 % -> 0.0 % | 0.60 | round holes within 0.1 (fillet faces 0.27) | 10 layers of CAD outlines |
| Thigh L / R | 0.00 | 23 % -> 0.0 % | 0.49 | 0.10 | 6 layers of CAD outlines (horn pocket, D1.7 pilots) |
| Calf L / R | 0.01 | 14 % -> 0.2 % | 0.85 | 0.33 (round holes 0.12) | 17 layers of CAD outlines; D1.75 pilot by the LED on the R calf |
| FuseClip | 0.00 | 18 % -> 0.0 % | 0.30 | 0.06 | CAD sections, sloped wall; stands clear of the belly panel |
| TopShellRaised | 0.00 | 9.4 % -> 3.1 % | 0.93 | 0.08 | Lug core bottom at Z 92.81, D4.5 lug holes, D1.7 pilots |
| Star ring | 0.08 | mean 0.10 mm | 0.34 | 0.00 (holes D3.4 not sampled) | Drawn from its dimensions; checked against its STL |

Layered parts have hidden faces inside (between layers); they do not show and are not counted above.

**Fasteners and small parts drawn:** 12 wheel ring M3x16 + ISO 7089 M3 washers (7 x 0.5) and 12 heat-set inserts; 6 hub rotor M2x4 + washers; 4 motor-to-calf M2.5; side panel M2x16, M2x20, M2x4 and the countersunk pivot screw (both sides); 3 Column_3 standoffs + 3 M2x16; 2 Column_2 standoffs; 16 thigh-to-flange screws; belly panel screws, column nuts and the FuseClip M2x16; deck ear washers and rear deck screws; the cover stacks; 2 encoder magnets. Head and washer sizes are ISO / DIN standard sizes, not project data.

**Not sourced, flagged:**
- Leg cables are not drawn: no document gives a path through the leg (only the deck-edge corridors and the calf groove are described).
- Motor-to-calf screws: length and head type (a socket head is drawn). Thigh-to-flange screws: spec (drawn as M2x4 from the hole sizes). Servo horn center screw, thigh cover screws and the driver-board bolts are not drawn. MotorBase M2x16 and servo ear screw head types.
- The draft deck layout against the deck as printed: the rear rail and the standing boards touch the rear deck screw heads (0.2 to 1 mm), and one draft post stands on an old wall of DeckPlate .8. Shown, not hidden.

**Triangle limit: 80,000.** All drawn parts as built are 58,235 triangles at start; with the two Star rings built (the design cards need them, so this happens at start) 60,299. The parts of the cover that is not offered are not built at all (building them would bring the total to 70,903). About 59,500 triangles are on screen at a time with one cover. Repeated screws share two low-polygon shapes and are merged into one triangle list per holder (173 draw calls with one cover).

Frame times, 60 frames each with the robot turning (measured at an earlier, equal-size build; the on-screen count is within a few hundred triangles):

| Median frame time, ms (p95) | Now, 70,687 triangles | x 2, 141,374 | x 4, 282,748 |
|---|---|---|---|
| GPU (GTX 1080), 1280 x 800 | 2.4 (8.9) | 3.7 (8.2) | 2.4 (12.1) |
| GPU, phone-like 390 x 844, CPU 4x slower | 5.5 (91) | 5.7 (56) | 7.4 (66) |
| No GPU (software WebGL), 1280 x 800 | 155 (187) | 234 (264) | 392 (421) |
| No GPU, phone-like 390 x 844, CPU 4x slower | 165 (191) | 273 (322) | 479 (525) |

With a GPU the frame time does not grow with the triangle count up to 283,000, so 80,000 keeps a smooth frame rate with more than three times headroom. Without a GPU the view runs at about 6 frames a second; each 10,000 triangles cost about 13 to 17 ms. Not measured: a real phone GPU (the GPU run used a desktop card with the CPU throttled).

**Left / right:** with Front = CAD +X, the part files and names ending in L are on the robot's RIGHT side (CAD +Z). File and part names are unchanged; the app shows the robot's true side in the part names ("Thigh cover, right" is the part from the file ending in L, drawn at CAD +Z). Print file names are unchanged.
