# Twisting helix tower

![Twisting helix tower](preview.png)

Turning the dial 264 degrees winds a flat wall of 22 bars into a helix. A steel pin in each bar moves 12 degrees in the slot of the next bar before it takes that bar along. Turning back straightens the wall again.

**Size:** base 200 mm across, longest bar 230 mm, about 337 mm tall.

**3D print edition:** 48 printed parts from 26 different files, about 859 g of PLA, on 6 plates. Nothing needs supports.

## Files

- `print/plates/plate-01.3mf` to `plate-06.3mf`: every printed part, laid out by colour for a 256 x 256 mm bed, with walls and infill already set. Open them one at a time.
- `print/stl/`: one STL for each different part, already lying on its print face. `_xN` says how many to print. An STL carries no settings, so use the table below.
- `print/assembled.stl`: the whole sculpture, for viewing only. Do not print it.
- `model/whole.step`: the original wooden design. Its holes are sized for wood, not for printing.
- `model/*.txt`: source files of the print edition.

Print at 100%. The holes are sized for the bought rods, so a scaled print will not fit them.

## What to buy

- Beech dowel, 12 mm, straight: 319 mm (post)
- 22 steel dowel pins, 4 x 12 mm (ISO 2338)
- Four stick-on rubber feet, about 12 x 3 mm
- Glue for PLA: thin super glue for plastic to plastic, 5-minute epoxy for wood or brass to plastic

## Print table

| File | Print | Plastic | Walls | Infill | Layer | Supports | Face down |
|---|---|---|---|---|---|---|---|
| `base_x1.stl` | 1 | PLA, cream | 3 | 15% | 0.2 mm | none | underside |
| `glide_ring_with_sleeve_x1.stl` | 1 | PLA, brown | 4 | 40% | 0.2 mm | none | underside |
| `dial_x1.stl` | 1 | PLA, brown | 4 | 15% | 0.2 mm | none | underside |
| `spacer_x21.stl` | 21 | PLA, tan | 4 | 100% | 0.2 mm | none | underside |
| `top_washer_x1.stl` | 1 | PLA, tan | 4 | 100% | 0.2 mm | none | underside |
| `top_bar_x1.stl` | 1 | PLA, brown | 4 | 20% | 0.2 mm | none | underside |
| `finial_x1.stl` | 1 | PLA, brown | 3 | 20% | 0.2 mm | none | underside |
| `bar_146mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_156mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_160mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_168mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_174mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_182mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_186mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_192mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_196mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_202mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_206mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_210mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_214mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_218mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_220mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_224mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_226mm_x1.stl` | 1 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_228mm_x2.stl` | 2 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |
| `bar_230mm_x2.stl` | 2 | PLA, cream | 4 | 20% | 0.2 mm | none | underside |

Turn on elephant-foot compensation (about 0.15 mm) if your first layer spreads. Before the long prints, try one moving joint: one bar on one spacer. It should spin freely with no wobble you can hear.

## Putting the printed version together

1. Sand the dowel until a spacer slides along it easily.
2. Glue the post into the base. Check that it stands square.
3. Press a steel pin 5 mm deep into the hole in the dial hub and in each long bar, so that 7 mm sticks out. Add a drop of glue if one is loose. The brown top bar has no pin.
4. Glue the glide ring to the base with its sleeve up. Slide the dial over the sleeve. A little candle wax under the dial helps.
5. Add a spacer, flange down, then the bar for that level, slot down. From the bottom up the lengths are 156, 168, 182, 192, 202, 210, 218, 224, 228, 230, 230, 228, 226, 220, 214, 206, 196, 186, 174, 160 and 146 mm.
6. Each bar points the other way from the one below: its slot sits over the pin of that bar. Put one small drop of glue between each spacer and the post, and keep it off the bars.
7. Check after every few bars that the dial still turns easily.
8. Finish with the flat top washer, then the brown top bar, slot over the last pin. Glue the washer, the top bar and the ball to the post while the wall stands flat.
9. Stick on the rubber feet.

## What changed for printing

- The 22 brass washers, which had to be glued at measured heights, are replaced by printed spacers with sleeves. They stack up and set the 11.8 mm spacing by themselves.
- The bars turn on those sleeves and not on the dowel.
- The dial and its hub are one piece.
- The wooden drive pins are now standard steel dowel pins.
- The ball on top is printed, with a larger flat.

## Checked

- No parts overlapped in a quick look at 14 dial positions from flat to fully wound.
- Each STL is one closed solid that fits a 256 x 256 mm bed, and the overhang check found no face that needs supports.

## Not checked

- Nobody has printed or built this yet. The clearances are drawn for a typical filament printer, and the printed fits were not simulated.
- No stress test was run on the printed parts.
- Clearance between the crank positions that were tested is unconfirmed.
- The one-after-another pick-up was simulated only for the wooden version. The pins and slots kept their positions here, but friction in plastic will differ.
- The height of the stack adds up over 22 levels. The post has a little spare length inside the ball to take that up.

Have someone qualified look over the design before it is used. Hold the base with your other hand as you turn the dial, and keep fingers out from between the bars.
