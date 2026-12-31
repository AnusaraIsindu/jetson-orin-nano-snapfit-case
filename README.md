# Snap-fit case for the Jetson Orin Nano Developer Kit

A two-part, 3D-printable case with no screws, inserts or glue. The tray clips into the cover, every port stays reachable, and it prints without supports.

It is also literally a black box, if you print it in black.

<img src="images/jetson-front.png" width="560" alt="Jetson Orin Nano Developer Kit sitting in an orange tray, with a black cover raised above it">

| Closed, front | Closed, ports side |
|---|---|
| ![Closed case with the Jetson inside, seen from the front](images/jetson-closed.png) | ![Closed case with the Jetson inside, seen from the ports side](images/jetson-closed-ports.png) |

*Computer renderings. The Jetson shown is NVIDIA's published 3D model of the kit.*

> **Check your board first.** This case is for the **Jetson Orin Nano Developer Kit**, with its stock fan and the black plastic frame it ships in. It does **not** fit the original Jetson Nano, a bare Orin module, or third-party carrier boards.

## Quick start

1. Download [`stl/tray.stl`](stl/tray.stl) and [`stl/cover.stl`](stl/cover.stl).
2. Print one of each, without supports. The files are already the right way up.
3. Press the kit into the tray, then push the cover down until it clicks.

## Features

- **No screws:** four wide clips on the tray lock into windows in the sides of the cover.
- **Holds the frame, not the board:** small crush ribs grip the kit's plastic frame, so nothing presses on the electronics.
- **Open where you need it:**
  - power, DisplayPort, USB, Ethernet and USB-C at the back
  - 40-pin header on the right
  - camera connectors on the left
  - a large opening at the front
- **Airflow:** a grille over the fan, plus side, rear and floor vents.
- **Easy to print:** both parts lie flat and need no supports.

| Dropping the cover on | Case only |
|---|---|
| ![Jetson in the tray with the cover raised, seen from the ports side](images/jetson-ports.png) | ![Tray and cover separated, without the Jetson](images/exploded.png) |

## Files

| Part | Print this | Edit this |
|---|---|---|
| Tray (bottom) | [`stl/tray.stl`](stl/tray.stl) | [`step/tray.step`](step/tray.step) |
| Cover (top) | [`stl/cover.stl`](stl/cover.stl) | [`step/cover.step`](step/cover.step) |

You need one of each. The STEP files open in SOLIDWORKS, Fusion, FreeCAD, Onshape and most other CAD programs. Both use the same origin, so they line up when imported together.

**Assembled size:** about 113 × 98 × 43 mm

## Printing

The tray prints flat on its base. The cover prints upside down, with the fan grille on the bed.

| Setting | Recommended |
|---|---|
| Supports | None |
| Material | PETG if you have it. PLA works too, but it is more likely to crack at the clips or soften near the heatsink |
| Colour | Black, for obvious reasons |
| Layer height | 0.2 mm |
| Walls | 4 or more |
| Cooling fan | Low, so the layers bond well. The clips depend on it |
| Bed size | At least 120 × 105 mm for one part at a time |

Print the first layer of the cover slowly on a clean bed, because the engraved text sits directly on it.

## Assembly

1. Leave the developer kit in its black plastic frame.
2. Press the frame evenly into the tray. It should be snug. If it is too tight, shave the small ribs lightly with a knife.
3. Lower the cover straight down and press firmly at each corner until all four hooks show in the side windows.
4. Add small stick-on feet so air can reach the floor vents.

**To open it:** push the two hooks on one side in through their windows with a small screwdriver, lift that side, then do the other side.

A little up-and-down play when you pull on the cover is normal.

## Troubleshooting

| Problem | Try this |
|---|---|
| Hooks do not click in | Clear any strings or blobs from the cover's windows, then file the hooks slightly |
| Cover is too tight to close | Lightly sand the outer faces of the clips |
| A clip snaps | Reprint the tray in PETG with more walls and less cooling |

To check a printed cover, measure these with calipers:

- **Inside width between the side walls:** 108.0 mm
- **Side windows:** 11 × 3.9 mm
- **Bottom edge of the cover to the bottom of a window:** 16.2 mm

## Status

Printed in PLA, assembled and working with a real developer kit. The printed copy has different text on the cover. The rest of the design is the same.

The fit was also checked in CAD against NVIDIA's 3D model of the kit, which is not included here. You can get it from NVIDIA.

## About the text

![Close-up of the engraved text LITERALLY A BLACK BOX](images/text-closeup.png)

People call AI a "black box" because nobody can fully see how it makes its decisions. This one is **LITERALLY A BLACK BOX**. Printing it in any other colour is also funny 😄

To remove the text, fill in the 0.6 mm deep letters in `step/cover.step`.

---

This is an independent project. It is not affiliated with or endorsed by NVIDIA. Product names are trademarks of their owners.
