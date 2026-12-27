# Pendulum wave

![Pendulum wave](preview.png)

Thirteen brass pendulums hang in a row. Press the thumb pad and let go: they start in a line, drift into waves, and line up again about every 20 seconds. There is no crank. The longest makes 21 full swings in 20 s, and each next one makes one more, up to 33.

**Size:** about 350 mm wide, 190 mm deep and 350 mm tall. The finished piece weighs about 1.6 kg.

## Files

| File | What it is |
|---|---|
| `print/plates/plate-01.3mf` to `plate-06.3mf` | Everything laid out for a 256 x 256 mm bed, one colour per plate, with walls and infill set |
| `print/stl/` | One STL per part, lying on its print face. `_x13` means print 13 |
| `print/assembled.stl` | The whole thing put together, for viewing only |
| `model/whole.step` | The original wooden design, for other CAD software |
| `model/*.txt` | Source of the print edition |

## Print

PLA, about 770 g in all. No part needs supports. 0.2 mm layers.

| Part | Quantity | Colour | Walls | Infill | Face down |
|---|---|---|---|---|---|
| base_half | 2 | sand | 3 | 15% | bottom |
| side_lower | 2 | sand | 4 | 20% | flat side |
| side_upper_right | 1 | sand | 4 | 20% | outside |
| side_upper_left | 1 | sand | 4 | 20% | outside |
| release_arm_right | 1 | sand | 4 | 40% | flat side |
| release_arm_left | 1 | sand | 4 | 40% | flat side |
| top_rail_half | 2 | walnut | 4 | 30% | back |
| hub | 13 | walnut | 4 | **100%** | flat side |
| thumb_pad | 1 | walnut | 3 | 20% | slotted underside |
| axle_cap | 2 | walnut | 3 | 20% | back |
| base_key | 3 | walnut (hidden) | 4 | 40% | flat side |

Keep the hubs at 100% infill. Their weight is part of the timing.

Print one hub first. A 9 mm bearing should slip in with light pressure, and a 4 mm rod should push into the end hole.

## Buy

| Item | Quantity |
|---|---|
| 684ZZ ball bearing, 4 x 9 x 4 mm | 15 |
| Brass ball knob, 20 mm, M4 thread | 13 |
| M4 brass hex nut | 13 |
| Brass rod, 4 mm, cut to the lengths below | 1.85 m in all, plus waste |
| Brass tube, 6 mm outside, 4 mm inside | 12 pieces of 18 mm, 2 of 10 mm, 2 of 5 mm |
| Stainless rod, 4 mm (axle) | 326 mm |
| Brass rod, 8 mm (weight bar) | 298 mm |
| Beech dowel, 8 mm (push bar) | 298 mm |
| Beech dowel, 6 mm | 4 pieces of 34 mm, 2 of 20 mm |
| Silicone tube, 9 mm outside, 6 mm inside | 2 pieces of 6.4 mm |
| Two-part epoxy, light oil, an M4 die | |

### Rod lengths

These differ from the wooden version, because a solid PLA hub is heavier than a walnut one. Cut within 0.3 mm. The lower 16 mm of each rod has an M4 thread.

| No. | Length | Swings in 20 s | | No. | Length | Swings in 20 s |
|---|---|---|---|---|---|---|
| 1 | 235.3 mm | 21 | | 8 | 121.5 mm | 28 |
| 2 | 211.7 mm | 22 | | 9 | 112.0 mm | 29 |
| 3 | 191.3 mm | 23 | | 10 | 103.4 mm | 30 |
| 4 | 173.5 mm | 24 | | 11 | 95.6 mm | 31 |
| 5 | 158.0 mm | 25 | | 12 | 88.6 mm | 32 |
| 6 | 144.3 mm | 26 | | 13 | 82.3 mm | 33 |
| 7 | 132.3 mm | 27 | | | | |

The counts are for small swings. At the full 18 degrees all of them run about 0.6% slower, equally, so the pattern stays the same.

## Put it together

1. Glue the base halves edge to edge. Glue the three bow-tie keys into the pockets underneath.
2. Glue each upper side frame to a lower one at the dovetails, flat on a table.
3. Hook the two rail halves together and glue them.
4. Rinse the bearings in solvent, away from flames, and add one drop of light oil. Packed grease stops the wave early.
5. Glue a bearing into the middle of each hub and each release arm, with a tiny smear of epoxy on the outer ring only.
6. Glue each rod 12 mm deep into its hub, lying flat so that it stays straight. Add the nut, then the ball.
7. Slide the row onto the axle, number 1 at the left, with an 18 mm spacer between neighbours. Add a 10 mm spacer at each end.
8. Glue the beech and brass bars into the release arms and slide the arms on. The beech bar goes in front of the rods, the brass bar behind. Add the 5 mm spacers.
9. Glue the 20 mm dowels 9 mm deep into the inside of the side frames, and push on the silicone sleeves.
10. Fit both side frames onto the axle, with each stop in its arm's curved slot. Join them with the rail and its four dowels.
11. Glue the frame into the base grooves. Glue on the thumb pad and the axle caps.
12. Tune each pendulum: count its swings in 20 s. If there are too few, screw the ball up. If there are too many, screw it down. Then lock the nut.

## Checked

- The timing formula reproduced the wooden version's swing counts, then gave the new lengths. Every new count is within 0.01 of a whole number.
- The parts share no space at the resting pose, by an exact check.
- In a quick look at 13 positions of each joint, only the release bar and the rods touch. That is its job.
- Every STL is closed and fits a 256 mm bed. The overhang check asked for no supports.

## Not checked

- Nobody has printed this yet. The printed fits are estimates, with no fit simulation.
- There was no stress test, and no new motion simulation of the print edition.
- Real friction and air drag make the swings die away sooner than the ideal pattern.
- Small print differences change the hub weight a little, so tuning the balls is part of the job.

Have someone qualified look over the design before relying on it, and keep fingers clear of the release bar when you let go.
