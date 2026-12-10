# GANTREL

The robot customizer for Gantrel, a small two-legged robot on wheels: pick a body style and accent colors, recolor any part, choose the top cover, and save or share your design.

---

## Usage

Open `index.html` in a browser. The whole robot is already on screen and ready to customize.

1. Pick a body style on the left. It colors the frame, legs and panels in black and gray.
2. Pick accent colors on the right. They color the wheels, top deck, top shell and small parts.
3. Tap any part of the robot to give it its own color. Name your design, save it, or save a picture of it.

## Overview

GANTREL shows a 3D model of the robot and repaints it as you choose. Every style card shows a small picture of the robot in that style, and the two kinds combine freely. Tapping a part opens its colors; picking one starts your own design, which you can name, save as a small file, open again later and share. Everything runs in the browser; nothing is uploaded. The page makes no network requests: it is one self-contained file and uses your system's fonts.

The robot on screen is an original stylized model drawn by the app itself from simple shapes. It is a stand-in for looks and colors, not the real part geometry.

## The customizer

| Area | What it does |
|---|---|
| **BODY STYLE** | Ten ready-made black and gray styles for the frame, legs and panels. Carbon Core, Graphite, Stealth, Ghost, Tuxedo and more. |
| **ACCENT COLORS** | Fifteen ready-made color sets for the hubs, clamp rings, top deck, top shell, fuse clip and magnet holders. Pit Crew, Fire Truck, Arctic, Night Ops and more. |
| **The robot** | Drag to turn, scroll to zoom. Hover to see a part's name, tap to recolor it. 3/4, side, front and top views, slow spin, and TAKE APART to pull the parts apart. |
| **Part colors** | Each part offers the colors of its material. ADD A COLOR adds your own color with a name. |
| **TOP COVER** | PRINTED (the top shell), CLEAR (a clear cover in clear, smoke, amber, blue or green tint with the electronics showing through) or FULL SHELL (a printed shell over the whole top of the body, with its own color). |
| **Design** | SURPRISE ME for a random pair, SAVE DESIGN and OPEN DESIGN for a small JSON file, SAVE PICTURE for a PNG of the robot, BACK TO PRESETS to drop your own colors. |

## Clear top cover

The clear cover is a concept: a clear PETG sheet, 0.75 mm, vacuum formed over a 3D-printed or CNC-cut mold, using a vacuum pump or a vacuum made from shop air. It takes the place of the printed top shell. It sits on the two front standoffs, held by the two existing M2x4 top screws (an M2 washer under each head is advised), and rests on both side panel tops. The cover and its mold are modeled as build 2026-12-10.32 (2026-12-10.32_ClearCover and 2026-12-10.32_CoverMold, STL and STEP). They are kept with the project files and are not included here; print the mold and vacuum form the sheet over it. The print files still hold the printed top shell.

## Full shell

FULL SHELL is build 2026-12-10.1: one PETG-CF piece that covers the top, both ends and the upper sides of the body, and takes the place of the printed top shell (TopShellRaised). It mounts only on parts that are already there: the two M2x4 top screws on the existing standoffs, in counterbores, and two straps that rest on the side panel tops. The power switch stays on top and the cable and USB end stays open. It is its own part with its own color; by default it takes the side panel color, and a body style card resets it to that color. Its color is kept with the cover choice in the browser, not in design files. When it is chosen, the print files hold `2026-12-10.1_FullShell.stl` in place of TopShellRaised. The source, STL, STEP and clearance report are in `Hardware/MyElectronics/3D_print_changes/fullshell_source/`.

## Print files

PRINT FILES, at the top right, is the second step for people who print the robot. It turns the design into one-color-per-plate 3MF files with print settings. It is the browser version of `theme_tool.py`, and given the same files and settings it writes the same plates; `PRINT_SETTINGS.md` adds one line naming the bed and writes theme names as code.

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
- The hub file is split into connected shells; the hub and its support tube stay together, and the clamp ring becomes a separate part packed with its own color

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

## Checks

Design files are schema-checked: known part groups only, colors as `#RRGGBB`, names and lengths capped. STL files are size-, triangle- and coordinate-checked on load, binary or ASCII; NaN, infinite and malformed files are rejected and listed. Export stays blocked until every part group is loaded or marked printed, the spool check passes and the build number is valid.

## Notes

No part files are included. GANTREL neither contains nor downloads any part geometry: the robot on screen is drawn from simple shapes, and for print files you load your own STL files.

The structural parts are PETG-CF in black and gray; the accent parts are ABS in eight colors. Your design choice is remembered in this browser; nothing else is stored. A saved design file holds the part colors and added colors; the top cover choice stays in the browser. Design files use the same format as THEMEMAKER theme files, so each app opens the other's.

The robot is Micro-Wheeled_leg-Robot by Mu Shibo with Li Yufeng, via NavBot-EN01.

Weights are 100 % infill estimates for comparing designs, not a substitute for slicing. Set slicer settings per plate from `PRINT_SETTINGS.md`; a 3MF cannot carry them in a way every slicer reads.

## Parts that are not printed

The motors, the hip servos, the circuit boards, the battery and the metal parts are drawn as placeholders at the sizes in the project CAD, in fixed colors, and are never part of a theme or the print files. The circuit boards are drawn as green PCBs. TAKE APART shows them all, including the boards under a printed shell and the two hip servos, which come out below the body.
