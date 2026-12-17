# 5 V 3 A Buck Converter

A small 2-layer buck converter board designed in KiCad 9. It steps a 7-25 V input down to a regulated 5 V output at up to 3 A, built around the **AP63300WU-7** synchronous buck regulator.

![Isometric](docs/images/iso.jpg)

| Top | Bottom |
|---|---|
| ![Top](docs/images/top.jpg) | ![Bottom](docs/images/bottom.jpg) |

## Specifications

| Item | Detail |
|---|---|
| Regulator | AP63300WU-7 (TSOT-26) |
| Input | 7-25 V on a JST-XH 2-pin connector |
| Output | 5 V, 3 A max, on a JST-XH 2-pin connector |
| Feedback divider | 158 k / 30.1 k (sets 5 V from the 0.8 V reference) |
| Inductor | 6.8 uH (Sunlord SWPA5040S) |
| Capacitors | 10 uF input, 2x 22 uF output, 100 nF, 47 pF |
| 3D model | AP63300 STEP model included in `hardware/3dmodels/` |
| Board | 30.6 x 11.2 mm, 2 layers, 1.6 mm, 11 components |

## PCB layout

Routed tracks and filled copper zones, one image per layer (bottom layer shown mirrored, as seen from underneath).

![Top copper](docs/images/layout-top-copper.png)

![Bottom copper](docs/images/layout-bottom-copper.png)

## Repository layout

```
hardware/      KiCad 9 project: schematic, PCB, project file
fabrication/   Gerbers, drill files, BOM and pick-and-place positions
docs/          Schematic PDF and renders
```

## Status

Design complete and routed. KiCad DRC reports 0 violations and 0 unconnected items. **Not yet assembled or tested.**

## Open it

Open `hardware/BUCK_CONVERTER.kicad_pro` in KiCad 9.

Designed by Jayanth Balaji M C.
