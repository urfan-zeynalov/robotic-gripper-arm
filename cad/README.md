# CAD

- `parts/`: SolidWorks parts
- `assemblies/`: SolidWorks assemblies
- `stl/`: exported files for printing

## Part status

| Part | CAD | STL |
|---|:---:|:---:|
| Base plate | 🔄 [`base-plate.SLDPRT`](parts/base-plate.SLDPRT) | ⬜ |
| Cradle plate (27 × 75 × 52 mm) | 🔄 [`cradle-plate.SLDPRT`](parts/cradle-plate.SLDPRT) | ✅ [`cradle-plate.stl`](stl/cradle-plate.stl) |
| Shoulder drum | 🔄 [`shoulder-drum.SLDPRT`](parts/shoulder-drum.SLDPRT) | ⬜ |
| Elbow drum | 🔄 [`elbow-drum.SLDPRT`](parts/elbow-drum.SLDPRT) | ⬜ |
| Upper arm, half A | 🔄 [`upper-arm-a.SLDPRT`](parts/upper-arm-a.SLDPRT) | ⬜ |
| Upper arm, half B | 🔄 [`upper-arm-b.SLDPRT`](parts/upper-arm-b.SLDPRT) | ⬜ |
| Forearm, half A | 🔄 [`forearm-a.SLDPRT`](parts/forearm-a.SLDPRT) | ⬜ |
| Forearm, half B | 🔄 [`forearm-b.SLDPRT`](parts/forearm-b.SLDPRT) | ⬜ |
| Wrist bracket | 🔄 [`wrist-bracket.SLDPRT`](parts/wrist-bracket.SLDPRT) | ⬜ |
| Wrist back plate | 🔄 [`wrist-back-plate.SLDPRT`](parts/wrist-back-plate.SLDPRT) | ⬜ |
| 30:1 cycloidal gearbox | Third-party | ✅ [`cycloidal-gearbox-30-to-1/`](stl/cycloidal-gearbox-30-to-1/) |

✅ Done · 🔄 In progress · ⬜ To do

## Printing

- Material: PETG
- Printer: Zortrax M200. The links are too long for its bed, so each one is split mid-link with a sleeve overlap joint (M3 bolts into heat-set inserts).
- Print one gearbox first and check the fit before printing the second.
