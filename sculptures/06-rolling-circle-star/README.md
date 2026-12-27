# Rolling circle star, 3D-print edition

![Preview](preview.png)

**How it moves.** The crank turns a wheel of 8 pegs, which drives one of 14 on the main shaft. The shaft carries a disc round on a crank pin, and the disc's eight pins slide in eight straight tracks. Each ball only goes back and forth, yet together they look like a circle rolling inside a circle. One full roll takes 1¾ turns of the crank.

**Size.** About 296 mm wide with the crank, 160 mm deep and 252 mm tall. The printed parts take about 700 g of PLA.

## Files

- `print/plates/plate-01.3mf` to `plate-06.3mf`: every printed part at full size, laid out for a 256 x 256 mm bed, one file per plate, with walls and infill set. Open them one at a time.
- `print/stl/`: one STL for each different part, already lying on its print face. `_x2` in a name means print two. An STL carries no settings, so take them from the table.
- `print/assembled.stl`: the whole thing, for viewing only.
- `model/whole.step`: the original wooden design. `model/*.part.txt` and `*.asm.txt`: the source of this print edition.

## What to buy

| Item | Qty |
|---|---|
| 10 mm beech dowel or aluminium rod: 92 mm (two shafts) | 2 |
| Same rod: 54 mm (handle) and 18.5 mm (crank pin) | 1 each |
| 5 mm brass rod, 33 mm | 8 |
| Wooden ball, 20 mm, with a 5 mm hole to the middle: 7 blue, 1 gold | 8 |
| Brass disc, 40 mm across, 10 mm thick (counterweight) | 1 |
| Countersunk screw, 4 × 40 mm | 8 |
| Epoxy or thick superglue, a little dry lubricant | |

## Print table

| Part (STL) | Qty | Colour | Plastic | Walls | Infill | Layer | Supports | Face down | Size, mm |
|---|---|---|---|---|---|---|---|---|---|
| `base_x1` | 1 | light wood | PLA | 3 | 12% | 0.2 mm | none | underside | 250 × 160 × 18 |
| `star_face_x1` | 1 | cream | PLA | 4 | 30% | 0.2 mm | none | underside | 242 × 224 × 9 |
| `rim_x1` | 1 | brown | PLA | 3 | 20% | 0.2 mm | none | flat side, rounded edge up | 224 × 224 × 4 |
| `bearing_post_x4` | 4 | brown | PLA | 4 | 25% | 0.2 mm | none | underside | 138 × 64 × 12 |
| `crank_arm_x1` | 1 | brown | PLA | 4 | 40% | 0.2 mm | none | square-edged side | 58 × 20 × 12 |
| `peg_wheel_8_x1` | 1 | brown | PLA | 5 | 60% | 0.2 mm | none | flat side, pegs up | 46 × 46 × 16 |
| `peg_wheel_14_x1` | 1 | brown | PLA | 5 | 60% | 0.2 mm | none | flat side, pegs up | 73 × 73 × 16 |
| `crank_web_x1` | 1 | light wood | PLA | 4 | 40% | 0.2 mm | none | underside | 115 × 44 × 9 |
| `rolling_disc_x1` | 1 | brown | PLA | 4 | 30% | 0.2 mm | none | underside | 100 × 100 × 9 |

## Putting it together

1. Glue the rim to the front of the star face. Clean the eight tracks until a 5 mm rod slides from end to end under its own weight.
2. Push the posts on to 10 mm rod and check that it spins. Ream the bores lightly if not. Screw the four posts to the base from below; the screws cut their own thread, so stop when they are snug.
3. Glue the crank pin and the counterweight to the crank web, and the web to the front end of a 92 mm shaft. Pass the shaft through the front post, slide on the 14-peg wheel with its pegs toward the back, and pass it through the back post. Glue the peg wheel only once its place is right.
4. Pass the other shaft through its two posts. Glue on the 8-peg wheel at the inner end, pegs toward the main shaft, and the crank arm and handle outside. The pegs must meet, not bottom out.
5. Glue the eight brass pins square into the rolling disc. Slide the disc on to the crank pin **without glue**.
6. Lower the star face on to the pins, one track each, then into its groove in the base. Turn the crank through two turns by hand. When it runs freely, glue the face in, and glue the balls on the pin ends.

## Changed for printing

- The pegs and their wheels are one piece, so 22 small glued pegs are gone.
- Turning bores are 10.6 mm on a 10 mm rod, glued ones 10.2 mm, tracks 5.5 mm for 5 mm pins, and the foot's groove is 0.4 mm wider than the face.
- Size and motion are the same as the wooden one.

## Checked

- The model builds without errors. No parts overlapped in a quick look at 13 places in the first crank turn, or at 13 more covering the rest of the roll.
- All 9 STLs are closed, lie flat, and fit a 256 mm bed. None needs supports on the face given.

## Not checked

- Contact between those positions, strength, and how the fits come out on a real printer.
- Friction in the tracks. This is the likeliest trouble: the tracks must all cross at one point, and pins that lean will bind.
- The pegs stand across the layers, so a hard jam could snap one. Don't force the crank.

## Before you use it

Nobody has printed or built this yet. Print one moving pair first and adjust your printer's hole or XY compensation until it turns freely. Keep fingers, hair and small children away from the moving parts, and have someone qualified check the design before it is used.
