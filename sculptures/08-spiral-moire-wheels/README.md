# Spiral moiré wheels, 3D-print edition

![Preview](preview.png)

**How it moves.** One crank turns two spiral-spoked wheels in opposite directions through gears, 0.6 of a turn for each turn of the crank. The front wheel's shaft runs inside the back wheel's hollow shaft. Where the spokes cross they should make rings that travel between hub and rim.

**Size.** About 335 mm wide, 160 mm deep and 322 mm tall, with 250 mm wheels. The printed parts take about 1.1 kg of PLA.

## Files

- `print/plates/plate-01.3mf` to `plate-12.3mf`: every printed part at full size, laid out for a 256 x 256 mm bed, one file per plate, with walls and infill set. Open them one at a time.
- `print/stl/`: one STL for each different part, already lying on its print face. `_x2` in a name means print two. An STL carries no settings, so take them from the table.
- `print/assembled.stl`: the whole thing, for viewing only.
- `model/whole.step`: the original wooden design. `model/*.part.txt` and `*.asm.txt`: the source of this print edition.

## What to buy

| Item | Qty |
|---|---|
| 10 mm beech dowel or aluminium rod: 72 mm (front wheel's shaft) | 1 |
| Same rod: 63 mm (crankshaft) | 1 |
| Same rod: 58 mm (handle) | 1 |
| Same rod: 47 mm (double gear and idler shafts) | 2 |
| Same rod: 45.5 mm (spacer posts) | 2 |
| Epoxy or thick superglue, a little dry lubricant | |

## Print table

| Part (STL) | Qty | Colour | Plastic | Walls | Infill | Layer | Supports | Face down | Size, mm |
|---|---|---|---|---|---|---|---|---|---|
| `base_left_x1` | 1 | light wood | PLA | 3 | 12% | 0.2 mm | none | underside | 206 × 160 × 18 |
| `base_right_x1` | 1 | light wood | PLA | 3 | 12% | 0.2 mm | none | underside | 160 × 110 × 18 |
| `plate_top_left_x1` | 1 | cream | PLA | 3 | 15% | 0.2 mm | none | front | 197 × 192 × 12 |
| `plate_top_right_x1` | 1 | cream | PLA | 3 | 15% | 0.2 mm | none | front | 189.4 × 92 × 12 |
| `plate_bottom_left_x1` | 1 | cream | PLA | 3 | 15% | 0.2 mm | none | front | 147.5 × 122 × 9 |
| `plate_bottom_right_x1` | 1 | cream | PLA | 3 | 15% | 0.2 mm | none | front | 188 × 122 × 12 |
| `rear_bridge_x1` | 1 | light wood | PLA | 4 | 20% | 0.2 mm | none | back | 243 × 233 × 9 |
| `gear_crank_18_x1` | 1 | dark brown | PLA | 4 | 25% | 0.2 mm | none | gear face, hub up | 80 × 79.1 × 26 |
| `gear_double_24_20_x1` | 1 | tan | PLA | 4 | 25% | 0.2 mm | none | large gear, hub up | 104 × 104 × 26 |
| `gear_idler_18_x1` | 1 | dark brown | PLA | 4 | 25% | 0.2 mm | none | gear face, hub up | 80 × 79.1 × 12 |
| `gear_back_30_with_shaft_x1` | 1 | tan | PLA | 5 | 40% | 0.2 mm | none | gear, hollow shaft up | 128 × 127.5 × 30 |
| `gear_front_25_x1` | 1 | dark brown | PLA | 4 | 25% | 0.2 mm | none | gear face, hub up | 107.9 × 107.7 × 16 |
| `wheel_back_x1` | 1 | red-brown | PLA | 4 | 40% | 0.2 mm | none | front, ring up | 250 × 250 × 7 |
| `wheel_front_x1` | 1 | dark brown | PLA | 4 | 40% | 0.2 mm | none | front, ring up | 250 × 250 × 7 |
| `hub_cap_x1` | 1 | tan | PLA | 3 | 20% | 0.2 mm | none | drilled side | 46 × 46 × 9 |
| `crank_arm_x1` | 1 | brown | PLA | 4 | 40% | 0.2 mm | none | square-edged side | 48 × 18 × 10 |

## Putting it together

1. Glue the four pieces of the round plate face down on a flat surface. The jigsaw joints slide together from above. Glue the two halves of the base.
2. Check that a 10 mm rod turns in every 10.6 mm hole, and that the hollow shaft turns in the plate.
3. Glue the plate into the front groove of the base, smooth side forward. Glue the two short posts into the holes in its back.
4. Glue shafts into the gears. How far each rod reaches in front of its gear: crank gear 25 mm, double gear 9 mm, idler 23 mm, 25-tooth gear 44 mm. Push the hollow shaft of the 30-tooth gear through the plate from behind.
5. From behind, put in the double gear (large gear toward the plate), the crank gear and the idler. Then slide the front wheel's shaft, with the 25-tooth gear glued on, into the hollow shaft. Turn the crank gear and see that both main shafts turn, in opposite directions.
6. Glue the rear bridge into its two grooves and on to the posts. All the shafts turn in it without glue.
7. At the front, glue the back wheel on to the hollow shaft, flush with its end. Glue the front wheel on the inner shaft with its ring toward the back, leaving a 4 mm gap between the wheels, then the hub cap. Glue on the crank arm and handle.

## Changed for printing

- The wheels are 250 mm across instead of 268 mm, so each prints flat in one piece on a 256 mm bed. The round plate behind them shrank to match, from 292 to 274 mm.
- The round plate is four pieces and the base is two, with glued jigsaw joints.
- The gears have their hubs, washers and the hollow shaft built in. The two gears on the middle shaft are one print, so they can't slip.
- The rear bridge is lower, and its upper post moved to the side, so that it fits the bed.
- Gear play is 0.4 mm instead of 0.3 mm. Turning bores are 10.6 mm, and the plate's main bearing is 20.6 mm for the 20 mm hollow shaft.

## Checked

- The model builds without errors. No parts overlapped in a quick look at 13 places over a full crank turn, or at 4°, 8°, 12° and 137°. The gear ratios are the same as in the wooden one.
- All 16 STLs are closed, lie flat, and fit a 256 mm bed. None needs supports on the face given. The two wheels leave only 3 mm at each edge of the bed, so turn off the brim and skirt.

## Not checked

- Contact between those positions, strength, and how the gears and fits come out on a real printer.
- The wheels are 4 mm thick and run 4 mm apart, so a warped one will rub. Let them cool on the bed.
- The gears are open at the sides, so keep fingers out while it turns.

## Before you use it

Nobody has printed or built this yet. Print one moving pair first and adjust your printer's hole or XY compensation until it turns freely. Keep fingers, hair and small children away from the moving parts, and have someone qualified check the design before it is used.
