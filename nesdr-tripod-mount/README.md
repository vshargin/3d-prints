# NESDR tripod mount

A 3D-printable holder that puts a Nooelec NESDR SMArt v5 RTL-SDR stick on a camera tripod (1/4"-20 screw). The stick stands upright in a ventilated sleeve: USB plug down through the bottom lip into a USB extension cable, SMA connector and antenna on top. The sleeve sits 45 mm off the tripod screw, so the extension cable's socket hangs beside the tripod head.

Also on [Printables](https://www.printables.com/model/1937907-nesdr-smart-v5-tripod-mount-rtl-sdr-14-20) and [MakerWorld](https://makerworld.com/en/models/3727031-nesdr-smart-v5-tripod-mount-rtl-sdr-1-4-20) (with a ready-to-print Bambu Studio profile).

![Self-tapping variant](images/preview-selftap.png)

## Variants

| File | Tripod screw goes into | Extra parts |
|---|---|---|
| `stl/nesdr-tripod-mount-selftap.stl` | A 5.4 mm hole the steel screw taps its own thread into | None |
| `stl/nesdr-tripod-mount-nut.stl` | A captive 1/4"-20 UNC hex nut slid in from the side of the foot | 1/4"-20 UNC nut (not M6: different pitch) |
| `stl/nesdr-tripod-mount-insert.stl` | A heat-set brass insert pressed in from below | 1/4"-20 UNC heat-set insert, 8 mm OD × 8 mm |

| Self-tapping | Captive nut | Heat-set insert |
|---|---|---|
| ![Self-tapping hole, from below](images/bottom-selftap.png) | ![Captive nut slot, from the end of the foot](images/side-nut.png) | ![Heat-set insert pocket, from below](images/bottom-insert.png) |

Self-tapping: thread the screw in slowly the first time and don't overtighten. It's fine for the ~40 g stick and whip; print the nut or insert version if the thread ever strips.

Insert: the pocket is 7.6 mm × 8.5 mm. Measure your insert's outer diameter first; the pocket should be OD − 0.4 mm. Press it in from below with a soldering iron (~240–250 °C for PETG) until flush, then hold a flat metal object on it for a few seconds so it sets square.

## Printing

- PETG, flat as exported (foot on the bed), no supports.
- 4 walls, 20–30 % infill.
- Overall size about 71 × 30 × 50 mm.

## Dimensions

- Stick: 59.1 × 16.9 × 14.2 mm, with 0.4 mm clearance per side.
- Sleeve: 2.4 mm walls, 50 mm tall, 2.4 mm bottom lip with a 13.4 × 11 mm opening for the USB plug.
- Vents: 8 mm stadium slots on both wide faces, z = 10–40 mm.
- Foot: 30 × 30 × 14 mm.

## Source

`src/nesdr-tripod-mount.scad` is the parametric OpenSCAD model the STLs are rendered from. Set `mount = "selftap" | "nut" | "insert"` (or use OpenSCAD's Customizer) and adjust the stick size, clearance and hole dimensions to fit your hardware.

To regenerate all three STLs from the repo's `nesdr-tripod-mount` folder:

```bash
for v in selftap nut insert; do
  openscad -o "stl/nesdr-tripod-mount-$v.stl" -D "mount=\"$v\"" src/nesdr-tripod-mount.scad
done
```

On macOS without Homebrew, use `/Applications/OpenSCAD.app/Contents/MacOS/OpenSCAD` in place of `openscad`.

To re-render the preview images in `images/` (zsh/bash):

```bash
for v in selftap nut insert; do
  for view in preview:55,0,25 back:55,0,205 bottom:140,0,25; do
    name=${view%%:*}; rot=${view#*:}
    openscad -o "images/$name-$v.png" -D "mount=\"$v\"" -D '$fn=96' \
      --render --imgsize=1600,1200 --camera=0,0,0,$rot,0 --viewall --autocenter \
      --colorscheme=Tomorrow --projection=perspective src/nesdr-tripod-mount.scad
  done
done
openscad -o images/side-nut.png -D 'mount="nut"' -D '$fn=96' \
  --render --imgsize=1600,1200 --camera=0,0,0,75,0,295,0 --viewall --autocenter \
  --colorscheme=Tomorrow --projection=perspective src/nesdr-tripod-mount.scad
```

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): remixes welcome, please credit and share alike. See [LICENSE](../LICENSE).
