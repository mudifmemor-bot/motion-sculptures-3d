# Iris sun

![Iris sun](preview.png)

Turn the crank and a hidden slotted ring swings 28 degrees and back. Twelve curved blades open like a camera aperture to show a golden sun, while twelve rays slide out 18 mm. One full turn opens and closes it.

**Size:** 300 mm wide, 120 mm deep (about 155 mm with the crank handle) and about 308 mm tall with the rays out. The finished piece weighs about 1.1 kg.

## Files

| File | What it is |
|---|---|
| `print/plates/plate-01.3mf` to `plate-09.3mf` | Everything laid out for a 256 x 256 mm bed, one colour per plate, with walls and infill set |
| `print/stl/` | One STL per part, lying on its print face. `_x12` means print 12 |
| `print/assembled.stl` | The whole thing put together, for viewing only |
| `model/whole.step` | The original wooden design, for other CAD software |
| `model/*.txt` | Source of the print edition |

## Print

PLA, about 1030 g in all. No part needs supports. 0.2 mm layers.

| Part | Quantity | Colour | Walls | Infill | Face down |
|---|---|---|---|---|---|
| base_right, base_left | 1 each | sand | 3 | 15% | bottom |
| back_panel_upper | 1 | sand | 3 | 20% | back |
| back_panel_hill | 1 | sand | 3 | 20% | back |
| sun_front | 1 | sand | 4 | 25% | front |
| slotted_ring | 1 | sand | 4 | 30% | back (chamfered side) |
| horizon | 1 | walnut | 3 | 20% | back |
| front_blade | 6 | walnut | 4 | 40% | back |
| connecting_rod | 1 | walnut | 4 | 40% | flat side |
| crank_disc | 1 | walnut | 4 | 40% | front |
| crank_arm | 1 | walnut | 4 | 40% | back |
| pin_cap | 2 | walnut | 3 | 40% | socket side |
| base_key | 2 | walnut (hidden) | 4 | 40% | flat side |
| back_blade | 6 | terracotta | 4 | 40% | back |
| golden_sun | 1 | gold | 3 | 20% | back |
| ray | 12 | gold | 4 | 30% | side with the pin hole |

The hill panel is 246 mm across on the bed, so print it without a brim.

Print the slotted ring first. A 4 mm brass rod should slide from end to end in all 24 slots. If it catches, sand the slots before you print the rest.

## Buy

| Item | Quantity |
|---|---|
| Solid brass rivet, flat head, 4 x 25 mm, trimmed to 22.5 mm | 6 |
| Solid brass rivet, flat head, 4 x 30 mm, trimmed to 29 mm | 6 |
| Solid brass rivet, flat head, 4 x 10 mm | 6 |
| Solid brass rivet, flat head, 4 x 16 mm | 6 |
| Brass rod, 4 mm | 12 pieces of 11 mm |
| Brass tube, 6 mm outside, 4 mm inside, opened to 4.1 mm | 6 pieces of 6.7 mm |
| Brass wood screw, countersunk, 3 x 25 mm | 6 |
| Beech dowel, 10 mm | 67 mm (shaft) and 52 mm (handle) |
| Beech dowel, 8 mm | 17 mm and 34 mm |
| Two-part epoxy, candle wax or dry PTFE lubricant | |

Rivet lengths are under the head.

## Put it together

1. Glue the base halves edge to edge, with the two bow-tie keys in the pockets underneath.
2. Glue the upper back panel to the hill at the dovetails, flat on a table. Glue the golden sun onto the round hub.
3. Glue a long rivet into the pin hole of each blade, head in front: 22.5 mm for the terracotta blades, 29 mm for the walnut ones.
4. Fit the terracotta blades to the front of the sun. The long rivet goes through its window. Glue a 10 mm rivet through the pivot hole into the face, and leave the blade free to turn.
5. Fit the walnut blades the same way over a brass spacer, with the 16 mm rivets.
6. Glue the 11 mm brass pins into the rays, flush in front. Lay the front face down on blocks and drop the rays into their lanes, pins up.
7. Glue the 34 mm dowel into the slotted ring. Wax the slots and lower the ring onto all 24 pins, with its chamfered side up. Turn it by hand: everything should move together.
8. Lower the back onto it. The hub goes through the ring, and the dowel comes out through the curved window. Turn it over and drive the six screws gently.
9. Glue the crank disc and the 17 mm dowel onto the shaft. Pass the shaft through the back panel and the horizon as you glue both into the base.
10. Slip the connecting rod over both dowels and glue on the pin caps. Glue on the crank arm and the handle.

## Changed from the wooden version

- The back panel, its rim and the hub are now one print, split below the sun to fit the bed.
- The face plate and the ray guide are now one print.
- Slots, pivots and bearing holes are a little looser, and the blades are 0.3 mm slimmer all round so that the extra play doesn't make them touch.

## Checked

- No parts overlapped in a quick look at 13 crank positions over nearly the full turn.
- Neighbouring blades in each layer keep at least 1 mm apart, by calculation, with no play in the joints.
- An exact check at the resting pose found shared space only where the six screws bite into their pilot holes, as intended.
- Every STL is closed and fits a 256 mm bed. The overhang check asked for no supports.

## Not checked

- Nobody has printed this yet. The printed fits are estimates, with no fit simulation.
- Nothing shows that the pins slide in the slots without jamming. That is the likeliest trouble, so test the ring first.
- There was no stress test, and no new motion simulation of the print edition.

Have someone qualified look over the design before relying on it. Keep fingers out from between the blades while it turns.
