# Motion sculptures 3D

Eleven tabletop kinetic sculptures as 3D models and 3D-print files. Ten are driven by one crank or dial; the pendulum wave is set off by a release bar.

![All eleven sculptures](overview.png)

| # | Sculpture | What it does | Printed parts | PLA, about | Plates |
|---|---|---|---|---|---|
| 00 | [Wave sculpture](sculptures/00-wave-sculpture) | 25 off-centre discs send a ripple through 12 rings | 92 | 1,720 g | 21 |
| 01 | [Flying bird](sculptures/01-flying-bird) | Two-part wings flap while the body bobs | 65 | 560 g | 6 |
| 02 | [Swimming whale](sculptures/02-swimming-whale) | A wave runs through ten body slices | 59 | 810 g | 6 |
| 03 | [Blooming flower](sculptures/03-blooming-flower) | Ten petals close to a bud and open again | 59 | 590 g | 7 |
| 04 | [Twisting helix tower](sculptures/04-twisting-helix-tower) | A flat wall of 22 bars winds into a helix | 48 | 860 g | 6 |
| 05 | [Orrery](sculptures/05-wooden-orrery) | Three planets and a moon turn on visible gears | 26 | 770 g | 8 |
| 06 | [Rolling circle star](sculptures/06-rolling-circle-star) | Eight balls in straight tracks look like a rolling circle | 12 | 700 g | 6 |
| 07 | [Boat on the waves](sculptures/07-boat-on-the-waves) | Six wave boards roll while a boat rises and pitches | 51 | 1,720 g | 23 |
| 08 | [Spiral moire wheels](sculptures/08-spiral-moire-wheels) | Two spoked wheels turn in opposite directions | 16 | 1,130 g | 12 |
| 09 | [Pendulum wave](sculptures/09-pendulum-wave) | 13 pendulums drift into waves and line up again | 29 | 770 g | 6 |
| 10 | [Iris sun](sculptures/10-iris-sun) | 12 blades open on a sun while its rays slide out | 39 | 1,030 g | 9 |

## Choose your files

| You want to | Use | Notes |
|---|---|---|
| Print a whole sculpture | `print/plates/*.3mf` | Laid out for a 256 x 256 mm bed, with walls and infill set |
| Print or reprint one part, or use a smaller bed | `print/stl/*.stl` | Lying on its print face. `_x4` in the name means print four |
| Look at it in 3D on GitHub | `print/assembled.stl` | For viewing only. Do not print it |
| Edit the design, or make it in wood | `model/whole.step` | The wooden version. Its holes are not sized for printing |

Each folder's README lists what to buy, the settings for every part, and how to put it together.

## Before you print

- **Nobody has printed these yet.** The fits are drawn for a typical filament printer and have not been tested, and the plate files have not been opened in a slicer. Check the preview in yours first.
- Print at 100%. The holes are sized for bought rods, tubes and bearings, so a scaled print will not fit them.
- Print one moving pair first, such as one disc or bar and the part it turns on, and check that it moves freely.
- No part should need supports on its chosen face. The largest parts nearly fill a 256 mm bed, so turn the brim and skirt off for them.
- Start with 06 for the fewest parts, or 01 for the least plastic, though 01 is fiddly to assemble.

## Safety

No stress tests were run on the printed parts. Have someone qualified look over a design before it is used. Keep fingers out of gears, links and closing gaps while a sculpture turns. These are display pieces with small parts, not toys for children.

## Credit

The wave sculpture is modelled after a wooden one shown in a video by [@stolyarium_](https://www.instagram.com/stolyarium_/).
