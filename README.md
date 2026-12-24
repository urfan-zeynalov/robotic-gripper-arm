# Robotic Gripper Arm

A 5-DOF desktop robotic arm with a gripper, built around an STM32, with a magnetic automatic tool changer planned as a later stage. The goal is to carry as much load as possible over a 60 cm reach while staying accurate enough to write by hand, using cheap hobby actuators, printed cycloidal gearboxes and as little filament as possible.

> **Status:** 🛠️ Design phase. Simulation done ([results](docs/simulation/)), links and base in progress in SolidWorks, first STL files added, firmware not started yet.

---

## Goals

| Target | Value |
|---|---|
| Reach | ≥ 60 cm |
| Payload | ≥ 500 g minimum, 1 kg target |
| Joint speed | ~60°/s |
| Motion quality | Accurate, no visible shake under load |
| Base rotation | ±170° (no slip ring, for now) |
| End tools | Swappable automatically via a magnetic tool changer (later stage) |
| Look | Unique, not the typical hobby-arm shape; minimal filament |

## Design

| Joint | Actuator | Transmission |
|---|---|---|
| Base rotation | 28BYJ-48 (swappable for a NEMA 17 later) | ~3:1 printed gears on a turntable bearing |
| Shoulder | NEMA 17 | 30:1 cycloidal gearbox |
| Elbow | NEMA 17, mounted at the shoulder | GT2 belt to a 30:1 cycloidal gearbox at the elbow |
| Wrist pitch | MG996R servo | Direct |
| Wrist roll | MG90S servo (180°) | Direct |

- **Links:** 30 cm upper arm and 25 cm forearm, printed in PETG. Each is split mid-link with a bolted sleeve joint to fit the print bed.
- **Base:** emergency stop button and screen on the front; 40 mm 12 V fans inside to cool the stepper drivers.
- **Gripper:** opens wide enough for a drink can.

## Features (planned)

- **Handwriting (first goal):** a fine-writing tool, a small 5-bar linkage driven by 2× SG90, so the arm can write notebook-size text in my own handwriting.
- **Magnetic tool changer (later stage):** end tools snap on magnetically, with power and signal through pogo pins.
- **Simulation:** a Python model of reach, joint torque, payload, handwriting accuracy and belt tension ([results](docs/simulation/)).
- **Vision:** webcam object recognition and picking.
- **Learning:** the long-term aim is for the arm to improve by trial and error, with the learning running on a laptop.

## Simulation results

The current design (30:1 cycloidals) was simulated before printing anything. Full results, plots and every assumption are in [`docs/simulation/`](docs/simulation/).

- Reach: 66.5 cm with the gripper (target 60 cm).
- Elbow, wrist pitch and wrist roll pass every case with at least a 1.5× torque margin.
- The shoulder is the weakest joint: 0.39 kg at 30 cm while moving at 40°/s. A counterbalance spring is the biggest single improvement (0.85 kg).
- The 28BYJ-48 base is too slow under load (about 11°/s with 500 g) and its play causes about 3 mm of error on 7 mm letters. Options: the spare NEMA 17, or closing the loop on its AS5600 encoder.
- The elbow gearbox sits at the elbow: at the shoulder, the GT2 belt would carry 293 N (rated 26 N).

## Hardware

| Part | Role |
|---|---|
| STM32F103C8T6 + ST-Link V2 | Main controller |
| 2× NEMA 17 (17HS4401S) + 2× A4988 | Shoulder and elbow |
| 28BYJ-48 + ULN2003 | Base rotation |
| MG996R, MG90S | Wrist |
| AS5600 encoders, limit switches | Position feedback and homing |
| XL4016 buck converter @ 6 V | Servo power rail |
| 12 V 5 A adapter | Main supply |

Full list with notes: [`docs/bom.md`](docs/bom.md)

## Repository layout

```
robotic-gripper-arm/
├── cad/            SolidWorks parts, assemblies, and exported STLs
├── firmware/       STM32CubeIDE project (C)
├── electronics/    Schematics, wiring, datasheets
├── docs/           Design notes, BOM, decisions log
├── media/          Photos and videos of the build
└── research/       Notes and drafts for the planned paper
```

## Roadmap

✅ Done · 🔄 In progress · ⬜ To do

| Status | Step |
|:---:|---|
| ✅ | Pick the architecture |
| ✅ | Order and receive the motors |
| ✅ | Choose the gearboxes and link lengths |
| 🔄 | CAD in SolidWorks (base, shoulder, elbow, links, wrist) |
| ✅ | Python simulation: reach, joint torque, payload, handwriting ([results](docs/simulation/)) |
| ⬜ | Print one gearbox and check the fit, then the second |
| ⬜ | Print and assemble the base and links |
| ⬜ | Firmware: stepper control, servo PWM, homing, serial commands |
| ⬜ | Pen tool and handwriting |
| ⬜ | Magnetic tool changer + automatic tool swapping |
| ⬜ | Closed-loop control with the AS5600 encoders |
| ⬜ | Webcam object recognition and picking |
| ⬜ | Trial-and-error learning from the laptop |
| ⬜ | Write up the research paper |

## Build log

Progress notes go in [`docs/build-log.md`](docs/build-log.md).

## Author

**Urfan Zeynalov**: EEE student at ADA University, working on embedded systems and robotics.
[Portfolio](https://urfan-zeynalov.github.io/portfolio/) · [LinkedIn](https://linkedin.com/in/urfan-zeynalov-eng)

## License

[MIT](LICENSE)
