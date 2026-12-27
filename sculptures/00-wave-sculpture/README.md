# Wave sculpture

![Wave sculpture](preview.png)

Turn the crank and one shaft turns 25 off-centre discs. They lift 25 sticks in turn, and a ripple runs through 12 rings and a centre button. Each ring travels 44 mm.

Modelled from a video of a wooden sculpture by @STOLYARIUM_.

**Size:** 330 mm base, 318 mm tall at the starting position, about 380 mm wide with the crank. The size is a guess from the video.
**Printed parts:** 92, about 1723 g of PLA by the tool's estimate.

Nobody has printed or built this version yet. Have someone qualified check the design before it is used. Keep fingers out of the moving parts while you turn the crank.

## Print files

- `print/plates/plate-01.3mf` to `plate-21.3mf`: every printed part at full size, laid out for a 256 x 256 mm bed, one file per plate, with walls and infill set. Open them one at a time.
- `print/stl/`: one file per different part, already lying on its print face. `_x4` means print four.
- `print/assembled.stl`: the whole thing, for viewing only.
- `model/whole.step`: the original wooden design. The other files in `model/` are the source of this print edition.

The 3MF files carry walls and infill for each part. An STL carries no settings, so take them from the table.

## What to buy

| Item | Quantity |
|---|---|
| Aluminium rod 10 mm, 325 mm long (shaft) | 1 |
| Straight steel wire 2 mm, 264 mm long (sets the cam angles) | 2 |
| Beech dowel 10 mm, 52 mm long (handle) | 1 |
| M3 grub screw, 5 or 6 mm long | 3 |


Also: glue for PLA, and a little dry lubricant (PTFE or wax) for sliding parts.

## Print table

| STL | Print | Plastic | Walls | Infill | Layer | Supports | On the bed | Size on the bed, mm |
|---|---|---|---|---|---|---|---|---|
| base_wedge_side_x2 | 2 | PLA, tan | 3 | 10% | 0.2 mm | none | underside | 233.3 x 165 x 18 |
| base_wedge_front_x2 | 2 | PLA, tan | 3 | 10% | 0.2 mm | none | underside | 233.3 x 165 x 18 |
| base_key_x8 | 8 | PLA, tan | 4 | 40% | 0.2 mm | none | underside | 24 x 14 x 7.6 |
| guide_key_x4 | 4 | PLA, tan | 4 | 40% | 0.2 mm | none | underside | 24 x 14 x 4.6 |
| side_panel_x2 | 2 | PLA, tan | 3 | 15% | 0.2 mm | none | outer face, ledge up | 227 x 114 x 16 |
| guide_lower_half_x2 | 2 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 140.7 x 114 x 9 |
| guide_upper_half_x2 | 2 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 150 x 114 x 9 |
| bearing_boss_x1 | 1 | PLA, brown | 4 | 30% | 0.2 mm | none | underside | 40 x 40 x 12 |
| cam_x25 | 25 | PLA, tan | 2 | 10% | 0.2 mm | none | plain face, hub up | 68 x 68 x 10 |
| cam_spacer_x2 | 2 | PLA, tan | 3 | 30% | 0.2 mm | none | either face | 23 x 23 x 8 |
| stop_collar_x2 | 2 | PLA, tan | 4 | 60% | 0.2 mm | none | either face | 20 x 20 x 7 |
| crank_arm_x1 | 1 | PLA, brown | 4 | 40% | 0.2 mm | none | chamfered face | 72 x 22 x 12 |
| stick_with_foot_x25 | 25 | PLA, tan | 4 | 40% | 0.2 mm | none | its side | 147 x 52 x 6 |
| centre_button_x1 | 1 | PLA, tan | 3 | 30% | 0.2 mm | none | underside | 20 x 20 x 9 |
| ring_01_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 44 x 44 x 9 |
| ring_02_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 64 x 64 x 9 |
| ring_03_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 84 x 84 x 9 |
| ring_04_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 104 x 104 x 9 |
| ring_05_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 124 x 124 x 9 |
| ring_06_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 144 x 144 x 9 |
| ring_07_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 164 x 164 x 9 |
| ring_08_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 184 x 184 x 9 |
| ring_09_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 204 x 204 x 9 |
| ring_10_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 224 x 224 x 9 |
| ring_11_x1 | 1 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 244 x 244 x 9 |
| ring_12_half_x2 | 2 | PLA, tan | 3 | 15% | 0.2 mm | none | underside | 255.2 x 182.5 x 9 |

`rings_01-11_nested_x1.stl` is a choice, not an extra: it prints rings 1 to 11 in one go, one inside the other with 2 mm gaps, in place of the eleven separate files. The plates already use it. Ring 11 is 244 mm across, so check that your printer reaches that far.

To save plates, let the slicer re-arrange the sticks. They pack tighter head to tail.


## Putting it together

1. Glue the four base wedges together with the eight keys from below. Let a side panel stand in each groove.
2. Glue each guide plate from its two halves and two thin keys. The key pockets face down.
3. Slide the discs on the 10 mm rod with all raised hubs facing the crank. The hubs set the gaps. The middle disc has a spacer on each side.
4. From the middle outward, turn each disc one small hole (30 degrees) further than the one before. The dot marks hole one. The first disc on each side points opposite to the middle disc. Both sides turn the same way as they go outward, so the piece is a mirror image left and right.
5. Push the two steel wires through all the discs, in opposite holes. If they go straight through, the angles are right. Then glue.
6. Fit the collars, side panels and boss, and glue the panels into the base. File a small flat on the shaft for the crank's grub screw.
7. Push the sticks up from below through both guide plates, then rest the lower plate on the ledges and the upper plate on the panels, and glue the plates.
8. Glue the rings and button on the sticks. Join the two halves of ring 12 first.


## What changed from the wooden design

- The base is four wedges, each guide plate two halves and the largest ring two halves, because they are larger than a 256 mm bed.
- Stick and foot are one print, and the ledge is part of the side panel.
- Discs have a raised hub and a ring of small holes, so spacing and angles need no measuring.
- The shaft is aluminium instead of beech. Rings have shallow sockets for the sticks.


## Checked

- The parts were compared for overlaps at 13 positions of one full crank turn, in a quick look at the meshes. None were found.
- An exact overlap check passed at the starting position and at 97, 203 and 311 degrees.
- Every STL is a closed, single solid, lies flat at height 0 and fits a 256 mm bed.
- No part needs supports by the tool's overhang check. The longest bridge is about 12 mm.

## Not checked

- Positions between the ones above.
- The printed fits. They are sized by hand (at least 0.2 mm a side where something slides or turns) and were not simulated or test printed. **Print one sliding pair first** and try it.
- Strength. No stress test was run.
- The plate files have not been opened in a slicer.
- That every ring drops back under its own weight. The sticks must slide freely.
