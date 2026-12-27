# Wooden orrery

![Wooden orrery](preview.png)

One crank turns a pegged wheel and a shaft with three gears. They swing Mercury, Venus and Earth round the sun on nested brass tubes, while a small gear train circles the moon round the Earth. Seven crank turns make one Earth year. In that time Mercury goes round 4 times, Venus about 1.6 times, and the moon 12 times.

**Size:** base 296 mm across, about 217 mm tall.

**3D print edition:** 26 printed parts from 26 different files, about 774 g of PLA, on 8 plates. Nothing needs supports.

## Files

- `print/plates/plate-01.3mf` to `plate-08.3mf`: every printed part, laid out by colour for a 256 x 256 mm bed, with walls and infill already set. Open them one at a time.
- `print/stl/`: one STL for each different part, already lying on its print face. `_xN` says how many to print. An STL carries no settings, so use the table below.
- `print/assembled.stl`: the whole sculpture, for viewing only. Do not print it.
- `model/whole.step`: the original wooden design. Its holes are sized for wood, not for printing.
- `model/*.txt`: source files of the print edition.

Print at 100%. The holes are sized for the bought rods, so a scaled print will not fit them.

## What to buy

- Brass tube, 0.45 mm wall, each size sliding over the next: 9 mm x 80.7 mm, 8 mm x 118.7 mm, 7 mm x 141.7 mm, and 6 mm x 20.7 mm
- Brass rod, 6 mm: 191 mm (centre rod)
- Brass rod, 5 mm: 77 mm (Earth), 24.5 mm (moon drive) and 19.3 mm (idler)
- Brass rod, 3 mm: 55 mm (Venus), 53 mm (moon), 43 mm (Mercury) and two of 11 mm (locating pins)
- Beech dowel, 10 mm: 100.5 mm (upright shaft), 48 mm (crankshaft) and 48 mm (handle)
- Wooden balls: 44 mm with a 6 mm hole (sun), 18 mm with a 5 mm hole (Earth), and 16, 11 and 9 mm with 3 mm holes (Venus, Mercury, moon), drilled to the middle and painted
- Brass disc, 28 mm across and 8 mm thick (counterweight)
- Eight M4 x 30 mm countersunk machine screws
- Glue for PLA: thin super glue for plastic to plastic, 5-minute epoxy for wood or brass to plastic

## Print table

| File | Print | Plastic | Walls | Infill | Layer | Supports | Face down |
|---|---|---|---|---|---|---|---|
| `base_middle_x1.stl` | 1 | PLA, cream | 3 | 12% | 0.2 mm | none | underside |
| `base_back_x1.stl` | 1 | PLA, cream | 3 | 12% | 0.2 mm | none | underside |
| `base_front_x1.stl` | 1 | PLA, cream | 3 | 12% | 0.2 mm | none | underside |
| `left_upright_x1.stl` | 1 | PLA, brown | 4 | 25% | 0.2 mm | none | inner flat side |
| `crank_bearing_x1.stl` | 1 | PLA, brown | 4 | 25% | 0.2 mm | none | inner flat side |
| `bridge_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | underside |
| `fixed_gear_48_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | underside |
| `mercury_gear_30_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | toothed side |
| `venus_gear_43_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | toothed side |
| `earth_gear_48_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | toothed side |
| `lay_gear_30_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | toothed side |
| `lay_gear_17_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | toothed side |
| `lay_gear_12_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | toothed side |
| `lay_stop_x1.stl` | 1 | PLA, brown | 4 | 40% | 0.2 mm | none | underside |
| `peg_wheel_14_x1.stl` | 1 | PLA, brown | 6 | 40% | 0.2 mm | none | back, pegs up |
| `peg_wheel_8_x1.stl` | 1 | PLA, brown | 6 | 40% | 0.2 mm | none | back, pegs up |
| `crank_arm_x1.stl` | 1 | PLA, brown | 4 | 40% | 0.2 mm | none | flat side |
| `mercury_arm_x1.stl` | 1 | PLA, cream | 4 | 40% | 0.2 mm | none | top, collar up |
| `venus_arm_x1.stl` | 1 | PLA, cream | 4 | 40% | 0.2 mm | none | top, collar up |
| `earth_arm_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | underside |
| `moon_wheel_36_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | underside |
| `moon_drive_pinion_12_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | underside |
| `idler_12_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | underside |
| `idler_cap_x1.stl` | 1 | PLA, tan | 4 | 100% | 0.2 mm | none | underside |
| `moon_pinion_12_x1.stl` | 1 | PLA, cream | 4 | 30% | 0.2 mm | none | underside |
| `moon_arm_x1.stl` | 1 | PLA, cream | 4 | 60% | 0.2 mm | none | top, collar up |

Turn on elephant-foot compensation (about 0.15 mm) if your first layer spreads. Before the long prints, try one moving joint: print the idler and the small moon drive pinion, and roll them together on two 5 mm rods held 24 mm apart.

## Putting the printed version together

1. Glue the three base pieces together by their dovetails on a flat surface, with the months facing up. Glue the 6 mm centre rod into the middle.
2. Clean every tooth and bore. Slide each brass tube over the next one down and check that they spin freely.
3. Glue the 30-tooth gear to the 7 mm tube, the 43-tooth gear to the 8 mm tube and the 48-tooth gear with a sleeve to the 9 mm tube. On all three the sleeve points down, and its end is level with the end of the tube.
4. Glue the wheels to the 100.5 mm dowel from the bottom up: 30, 17 and 12 teeth, sleeves up, each standing on the sleeve below. The first tooth face sits 16 mm above the bottom end of the dowel. Add the large pegged wheel on the last sleeve with its pegs down, then the stop ring 0.3 mm above it.
5. Screw both uprights to the base from below. Put the 48 mm crankshaft through the crank bearing with the small pegged wheel on its inner end.
6. Lower the three tubes over the centre rod, 7 mm first, then 8, then 9, and stand the upright shaft in its hole so that all three pairs of gears mesh.
7. Slide the bridge over the 9 mm tube and the upright shaft, and screw it down. Press the two 11 mm pins into it and glue the fixed 48-tooth gear on top.
8. Turn the crank before you go on. It must run freely through several turns.
9. Glue the long Earth arm to the 9 mm tube with the 5 mm rods for the idler and the Earth in place, and the counterweight on its tail. Under the arm goes a 12-tooth pinion on the 24.5 mm rod, and on top of the same rod the 36-tooth wheel.
10. Add the idler with its cap, then the 6 mm tube with the last pinion and the moon arm. The idler and the moon tube turn freely, and their rods do not.
11. Glue on the Venus arm, then the Mercury arm, collars down. Add the stalks and balls, the crank arm and the handle.

## What changed for printing

- The base is 296 mm across, not 300, and comes in three pieces with dovetails.
- The pegs are printed in one piece with their wheels, so there are no 22 pegs to glue.
- The spacers are one piece with the gears and arms.
- The gears have more play between the teeth, and their first two layers are slightly smaller, so that a spread first layer cannot jam them.
- The wood screws are now M4 machine screws that cut their own thread in 3.3 mm holes.

## Checked

- No parts overlapped in a quick look at 14 positions over the first crank turn, or at 13 more spread over the full seven turns.
- The gap between the teeth measures 0.37 to 0.38 mm in the starting pose for all six toothed gear pairs, against about 0.29 mm in the wooden version.
- Each STL is one closed solid that fits a 256 x 256 mm bed, and the overhang check found no face that needs supports.

## Not checked

- Nobody has printed or built this yet. The clearances are drawn for a typical filament printer, and the printed fits were not simulated.
- No stress test was run on the printed parts.
- Clearance between the crank positions that were tested is unconfirmed.
- The moon gears speed the motion up, so they are the likeliest place to bind.
- The printed pegs stand across the layers and could snap if the crank is forced. Rough hand figures suggest that they should stand a gentle push.

Have someone qualified look over the design before it is used. Keep fingers out of the open gears and pegs while it turns.
