# CAD

- `parts/`: SolidWorks parts
- `assemblies/`: SolidWorks assemblies
- `stl/`: exported files for printing

## Part status

| Part | CAD | STL |
|---|:---:|:---:|
| Base plate | 🔄 | ⬜ |
| Cradle plate (27 × 75 × 52 mm) | 🔄 | ✅ [`cradle-plate.stl`](stl/cradle-plate.stl) |
| Shoulder drum | 🔄 | ⬜ |
| Upper arm, half A | 🔄 | ⬜ |
| Upper arm, half B | 🔄 | ⬜ |
| Forearm, half A | 🔄 | ⬜ |
| Forearm, half B | ⬜ | ⬜ |
| 30:1 cycloidal gearbox | Third-party | ✅ [`cycloidal-gearbox-30-to-1/`](stl/cycloidal-gearbox-30-to-1/) |

✅ Done · 🔄 In progress · ⬜ To do

## Printing

- Material: PETG
- Printer: Zortrax M200. The links are too long for its bed, so each one is split mid-link with a sleeve overlap joint (M3 bolts into heat-set inserts).
- Print one gearbox first and check the fit before printing the second.
