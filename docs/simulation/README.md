# Simulation: design of 22 Dec 2026 (30:1 cycloidals)

A Python model of the current design that checks every joint's torque against a real torque-speed curve with a 1.5× margin, plus reach, payload, handwriting precision, belt tension and power.

- [summary.md](summary.md): full results, ranked design changes and every assumption
- [config.yaml](config.yaml): every parameter of the design; estimated values are tagged `ASSUMED`

## Plots

| | |
|---|---|
| Reach | ![Reach](plots/workspace.webp) |
| Max payload | ![Payload map](plots/payload_map_30to1.webp) |
| Torque vs speed | ![Torque vs speed](plots/torque_vs_speed.webp) |
| Handwriting error | ![Handwriting error](plots/handwriting_error_30to1.webp) |

## Key results

- Reach 66.5 cm with the gripper (target 60 cm).
- Elbow, wrist pitch and wrist roll pass every case.
- Shoulder is the weakest joint: 0.39 kg at 30 cm while moving at 40°/s.
- The 28BYJ-48 base keeps its margin only up to about 11°/s with 500 g and causes about 3 mm of error on 7 mm letters.
- The elbow gearbox must sit at the elbow: at the shoulder the GT2 belt would carry 293 N (rated 26 N).
