# Boat on the waves, 3D-print edition

![Preview](preview.png)

**How it moves.** The crank turns the right shaft, and two coupling rods make the left shaft turn with it. Off-centre discs on both shafts carry six wave boards round small circles, each 60° behind the last, so the sea rolls. The boat rides on its own two discs, 110° out of step, so it rises, falls and pitches.

**Size.** 330 mm wide, about 218 mm deep with the crank and 291 mm tall. The printed parts take about 1.7 kg of PLA.

## Files

- `print/plates/plate-01.3mf` to `plate-23.3mf`: every printed part at full size, laid out for a 256 x 256 mm bed, one file per plate, with walls and infill set. Open them one at a time.
- `print/stl/`: one STL for each different part, already lying on its print face. `_x2` in a name means print two. An STL carries no settings, so take them from the table.
- `print/assembled.stl`: the whole thing, for viewing only.
- `model/whole.step`: the original wooden design. `model/*.part.txt` and `*.asm.txt`: the source of this print edition.

## What to buy

| Item | Qty |
|---|---|
| 10 mm beech dowel or aluminium rod: 175 mm (right shaft) | 1 |
| Same rod: 161 mm (left shaft) | 1 |
| Same rod: 155 mm (tie rods) | 2 |
| Same rod: 40 mm (handle) | 1 |
| Straight steel wire or rod, 2 mm, 135 mm long | 2 |
| Epoxy or thick superglue, thin superglue, a little dry lubricant | |

## Print table

| Part (STL) | Qty | Colour | Plastic | Walls | Infill | Layer | Supports | Face down | Size, mm |
|---|---|---|---|---|---|---|---|---|---|
| `base_left_x1` | 1 | light wood | PLA | 3 | 15% | 0.2 mm | none | underside | 186 × 175 × 18 |
| `base_right_x1` | 1 | light wood | PLA | 3 | 15% | 0.2 mm | none | underside | 186 × 165 × 18 |
| `front_plate_left_x1` | 1 | light wood | PLA | 3 | 20% | 0.2 mm | none | back | 120 × 115 × 9 |
| `front_plate_right_x1` | 1 | light wood | PLA | 3 | 20% | 0.2 mm | none | back | 190 × 115 × 15 |
| `back_plate_left_x1` | 1 | light wood | PLA | 3 | 20% | 0.2 mm | none | back | 212 × 121 × 9 |
| `back_plate_right_x1` | 1 | light wood | PLA | 3 | 20% | 0.2 mm | none | back | 121 × 98 × 9 |
| `sun_x1` | 1 | yellow | PLA | 3 | 15% | 0.2 mm | none | front | 200 × 84 × 6 |
| `wave_1_left_x1` | 1 | dark blue | PLA | 3 | 20% | 0.2 mm | none | back | 150 × 99.5 × 6 |
| `wave_1_right_x1` | 1 | dark blue | PLA | 3 | 20% | 0.2 mm | none | back | 140 × 99.5 × 6 |
| `wave_2_left_x1` | 1 | dark blue | PLA | 3 | 20% | 0.2 mm | none | back | 150 × 108.5 × 6 |
| `wave_2_right_x1` | 1 | dark blue | PLA | 3 | 20% | 0.2 mm | none | back | 140 × 108.4 × 6 |
| `wave_3_left_x1` | 1 | mid blue | PLA | 3 | 20% | 0.2 mm | none | back | 150 × 117.5 × 6 |
| `wave_3_right_x1` | 1 | mid blue | PLA | 3 | 20% | 0.2 mm | none | back | 140 × 117.4 × 6 |
| `wave_4_left_x1` | 1 | mid blue | PLA | 3 | 20% | 0.2 mm | none | back | 150 × 127.5 × 6 |
| `wave_4_right_x1` | 1 | mid blue | PLA | 3 | 20% | 0.2 mm | none | back | 140 × 127.5 × 6 |
| `wave_5_left_x1` | 1 | pale blue | PLA | 3 | 20% | 0.2 mm | none | back | 150 × 136.5 × 6 |
| `wave_5_right_x1` | 1 | pale blue | PLA | 3 | 20% | 0.2 mm | none | back | 140 × 136.5 × 6 |
| `wave_6_left_x1` | 1 | pale blue | PLA | 3 | 20% | 0.2 mm | none | back | 150 × 145.5 × 6 |
| `wave_6_right_x1` | 1 | pale blue | PLA | 3 | 20% | 0.2 mm | none | back | 145.5 × 140 × 6 |
| `cam_1_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_2_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_3_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_4_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_5_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_6_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_rod_A_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_rod_B_x2` | 2 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `cam_boat_R_x1` | 1 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 70 × 70 × 12 |
| `cam_boat_L_x1` | 1 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 70 × 70 × 12 |
| `cam_hub_x4` | 4 | brown | PLA | 4 | 30% | 0.2 mm | none | side disc | 66 × 66 × 12 |
| `end_disc_x2` | 2 | light wood | PLA | 4 | 30% | 0.2 mm | none | either | 66 × 66 × 3 |
| `coupling_rod_x2` | 2 | brown | PLA | 4 | 40% | 0.2 mm | none | back | 202 × 62 × 6 |
| `boat_carrier_x1` | 1 | mid blue | PLA | 4 | 30% | 0.2 mm | none | back | 223 × 106 × 6 |
| `hull_x1` | 1 | brown | PLA | 3 | 15% | 0.2 mm | none | deck | 106 × 30 × 22 |
| `cabin_x1` | 1 | tan | PLA | 2 | 15% | 0.2 mm | none | underside | 24 × 15 × 11 |
| `mast_and_sails_x1` | 1 | white | PLA | 4 | 40% | 0.2 mm | none | flat back | 122 × 92 × 7 |
| `pennant_x1` | 1 | red | PLA | 3 | 100% | 0.2 mm | none | back | 24 × 9 × 2 |
| `crank_arm_x1` | 1 | brown | PLA | 4 | 40% | 0.2 mm | none | square-edged side | 56 × 20 × 10 |

The mast stands above the sails on the bed, so a filament change at 3 mm height gives it its own colour.

## Putting it together

1. Glue the two halves of each wave board, both plates and the base on a flat surface. The jigsaw joints slide together from above. Wipe off squeezed-out glue, and check that the boards are flat.
2. Check every pair before stacking: boards and rods should turn on their discs, and the shafts in the plates, without force.
3. Lay the parts out from the front: end disc, 1, 2, 3, a spacer hub, the boat disc (R on the right shaft, L on the left), a spacer hub, 4, 5, 6, A, B. Every disc has its side disc toward the back and its number toward the front.
4. Stack both shafts at the same time from the back, dropping each board over its pair of discs as you go: rods on B and A, waves 6, 5 and 4, the boat carrier, then waves 3, 2 and 1, and the end discs. Put each pair of discs on just before the board that rides on it, and the spacer hubs on both sides of the boat discs. The slotted end of the carrier goes on the right shaft.
5. Push one 2 mm wire through the small hole in every disc of each stack. That sets all the angles, so nothing has to be measured. Turn it by hand, then run a little thin superglue in along the shaft and the wire. Keep it off the boards.
6. Glue the back plate into its groove. Put the shafts in it, then the front plate and the tie rods, and glue those. Leave the shafts unglued in the plates.
7. Glue the crank arm and handle to the right shaft. Glue the hull on the carrier's tongue, then the cabin, the mast and sails, and the pennant on the flat back of the mast. Glue the sun behind the back plate, at the left as seen from the front.

## Changed for printing

- Each off-centre disc is one piece with the spacer behind it, and a wire through all of them sets the angles. The wooden one has 46 separate discs glued by eye.
- The base, both plates and the six wave boards are longer than the bed, so each is two pieces with glued jigsaw joints. The joints in the plates and the base don't line up.
- The front bearing is part of the plate, and the mast and sails are one flat print.
- Boards have 0.8 mm play on their discs, or 1.8 mm at the left shaft. The rods have 0.7 mm. Shafts turn in 10.6 mm holes.

## Checked

- The model builds without errors. No parts overlapped in a quick look at 13 places over a full crank turn, or at 45°, 90°, 135°, 180° and 270°.
- All 38 STLs are closed, lie flat, and fit a 256 mm bed. None needs supports on the face given.

## Not checked

- Contact between those positions, strength of the glued joints, and how the fits come out on a real printer.
- Friction. Six boards and two rods rub on 18 discs, so it will be stiffer than the model suggests. Sand the disc rims smooth.
- The jigsaw lines will show on the waves and plates unless you fill and paint them.
- The window in the back plate leaves the moving rods within reach of fingers.

## Before you use it

Nobody has printed or built this yet. Print one moving pair first and adjust your printer's hole or XY compensation until it turns freely. Keep fingers, hair and small children away from the moving parts, and have someone qualified check the design before it is used.
