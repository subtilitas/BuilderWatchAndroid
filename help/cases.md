# Cases

## Round display: watch case with bracelet

For the Waveshare ESP32-S3-Touch-AMOLED-1.43.

File: [round-amoled-watch.3mf](../cases/round-amoled-watch.3mf), 6 MB, units in millimetres. All parts are laid out on one
plate of about 175 x 145 mm.

![The parts of the case](../images/case-parts.png)

| Part | Count | Size in mm |
|---|---|---|
| body | 1 | 51.2 x 59.1 x 13.9 |
| back | 1 | 50.6 x 58.7 x 3.3 |
| clasp tongue | 1 | 18.0 x 34.6 x 4.0 |
| clasp ladder | 1 | 18.0 x 28.2 x 4.0 |
| clasp keeper | 1 | 20.4 x 5.2 x 5.5 |
| end link | 2 | 21.6 x 12.0 x 4.0 |
| links 1 to 4, tapering | 2 each | 21.3 to 18.6 wide, 12.0 x 4.0 |
| link 5 | 9 | 18.0 x 12.0 x 4.0 |

Not stated yet: material, print settings, screws, link pins and battery size.

The maker of the board publishes its outline as
[STEP and DXF files](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-1.43/tree/main/hardware/mechanical).

## Round display: watch case for a 19 mm band

For the Waveshare ESP32-S3-Touch-AMOLED-1.43, with room for a battery of type 502030 (250 mAh), and for a bought watch band.

File: [watch-case-19mm-band.3mf](../cases/watch-case-19mm-band.3mf), 3.2 MB, units in millimetres. Both parts are laid out on one
plate in print direction. The file holds no print settings.

![The finished watch case](../images/watch-case-19mm-band.jpg)

![The parts of the case](../images/watch-case-19mm-band-parts.jpg)

| Part | Count | Size in mm |
|---|---|---|
| body | 1 | 51.0 x 57.6 x 15.6 |
| back | 1 | 48.8 x 45.1 x 1.2 |

The closed watch is 17.2 mm high. The case has been printed once and fits. How it runs with a
battery is not measured. The watch is not protected against water: the USB opening is open.

### To buy

| Count | Part |
|---|---|
| 4 | countersunk screws M2 x 10 (DIN 965 or ISO 14581, head 3.8 mm) |
| 2 | spring bars, 20 mm long, 1.5 mm thick, tips up to 1.1 mm; 19 mm also works |
| 1 | watch band, up to 3.8 mm thick at the bar |

The plug body of the USB-C cable may be at most 12.35 x 6.5 mm.

### Print settings

- PETG, 0.4 mm nozzle, about 14 g.
- Layer height 0.12 mm, 4 walls, infill 40 percent.
- No brim, no support. Bambu Studio warns about an overhang in the body.
- Elephant-foot value 0.15 mm, for the joint between body and back.
- Seam on the side away from USB.
- Bridge direction in the body: across the 19 mm of the band.

### Warning: battery

**Do not connect the battery to the board as delivered.** The board charges with 0.5 A or 2 A, depending on its version. A 250 mAh
battery of this type takes 0.25 A at most. Too much current can make the battery swell or burn. Change the resistor R23 first. It
sets the charge current.

The change of R23 is not described here, because nobody has measured it yet. Without it, use the watch on USB only, with no battery connected.

### Assembly

1. Put in the memory card if you want one, and install the clock. The card slot and the keys BOOT and RST are closed in later.
2. Take the four orange films off the brass standoffs.
3. Lay the glass on a soft cloth. Lower the body over it, the USB socket towards the oval opening.
4. Put the back on, flat side in. Turn in the four screws crosswise until the heads lie flush. Do not pull them tight.
5. Cut the band to 18.7 mm at the case. Put in the spring bars: one tip first, then press the other tip in and swing it under the
   hood. Pull hard on the band. The bars must not move.

Use no screws longer than 10 mm: a screw of 12 mm reaches the board.
Without rotation in the settings, the picture is upright with USB at 9 o'clock.

## 7 inch display: brick wall case

For the Waveshare ESP32-S3-Touch-LCD-7 (800 x 480), not for the 7B.

File: [wall-case-7inch.3mf](../cases/wall-case-7inch.3mf), 0.3 MB, units in millimetres. The parts lie in print direction on four
plates for a bed of 180 x 180 mm. The file holds no print settings.

![The finished wall case](../images/wall-case-7inch.jpg)

![The parts of the case](../images/wall-case-7inch-parts.jpg)

| Part | Count | Size in mm | Plate |
|---|---|---|---|
| wall | 1 | 220.0 x 26.0 x 138.0 | 1, diagonal |
| brick course | 1 | 220.0 x 26.0 x 7.2 | 2, diagonal |
| coping | 1 | 222.6 x 28.6 x 5.5 | 3, diagonal |
| cross beam | 1 | 176.0 x 14.0 x 40.0 | 4 |
| frame | 2 | 132.9 x 135.0 x 16.0 | 4 |

**This case has not been printed yet.** All fits are computed from the maker's drawing and STEP file. The slot for the glass is
2.0 mm deep. The edge of the glass is 1.5 mm thick.

### To buy

| Count | Part |
|---|---|
| 1 | USB-C extension cable with a panel socket, two M3 threads 17.4 mm apart, 0.2 to 0.3 m long |
| 2 | countersunk screws M3 x 8, for the USB-C socket |
| 6 | heat-set inserts M3, 4 mm long, for holes of 4.0 mm |
| 2 | countersunk screws M3 x 16, for the coping |
| 4 | cap screws M3 x 6, head up to 6 mm across, cross beam to wall |
| 4 | cap screws M3 x 10 with nuts, frames to cross beam |

The screw lengths are computed.

### Print settings

- Trial slicing in Bambu Studio for the Bambu Lab A1 mini, PETG, 0.4 mm nozzle, layer height 0.2 mm, no brim, no support: about
  285 g and 12.5 hours for all four plates.
- The wall, the brick course and the coping fit this bed only as they lie, diagonally. The coping keeps 2.6 mm to the edge of the
  bed, the cross beam 2.0 mm. There is no room for a brim there.
- Wall and brick course have one color, the other parts a second one. Every plate has one color.
- The webs of the frames and of the cross beam are bridges of about 9 mm.

### Assembly

1. Install the clock on the board first. The keys BOOT and RESET are closed in later.
2. Melt the six inserts in: four into the back of the wall, two into its top.
3. Screw the USB-C socket into the left side of the wall, seen from the front.
4. Screw the cross beam to the back of the wall, M3 x 6. The heads go through the large holes of the beam.
5. Screw the two frames to the ends of the cross beam, M3 x 10 with nuts. The wall stands in the seats of the frames.
6. Hold the display with its USB sockets on the left, seen from the front. The picture is upright this way. Plug the cable into the
   socket UART1.
7. Slide the glass down into the slot from above. Lay the spare cable into the space below the board.
8. Put on the brick course and the coping. Turn in the two screws M3 x 16.

If the glass rattles, put a strip of thin foam tape behind its edge.

The opening with the brick bars at the bottom and the two rails inside are for a speaker of 30 x 20 mm and an amplifier board
MAX98357A. The clock has no sound on this board. Leave them empty.

## Other boards

No case design for the ES3C28P, the ESP32-2432S028R and the JC3248W535.

## Licence

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Creative Commons Attribution,
NonCommercial, ShareAlike), Julian Wingert. It covers the case files and the pictures of the cases and their parts. See
[cases/LICENSE.md](../cases/LICENSE.md).
