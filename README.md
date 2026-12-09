# Robotic Gripper Arm

A 6-axis desktop robotic arm with a gripper and a **magnetic automatic tool changer**, built around an STM32. The goal is to carry as much load as possible over a 60 cm reach while staying accurate and free of shake, using cheap hobby actuators and as little 3D-printing filament as possible.

> **Status:** 🛠️ Design phase. CAD in progress in SolidWorks, parts on hand, firmware not started yet.

---

## Goals

| Target | Value |
|---|---|
| Reach | ≥ 60 cm |
| Payload (with gripper) | ≥ 1 kg |
| Motion quality | Accurate, no visible shake under load |
| Base rotation | ±170° (no slip ring, for now) |
| End tools | Swappable automatically via magnetic tool changer |
| Look | Unique, not the typical hobby-arm shape; minimal filament |

## Features (planned)

- **Stepper base:** NEMA 17 in the centre of the base for 360°-class rotation, geared for torque.
- **Servo joints:** a mix of MG996R and MG90S servos, with gear reduction instead of more expensive servos.
- **Magnetic tool changer:** end tools snap on magnetically, and power/signal go through magnetic charging-style pogo pins.
- **Tools:**
  - Gripper (main tool)
  - Pen tool
  - Fine-writing tool: a small 5-bar linkage driven by 2× MG90S, so the arm can write notebook-size text in my own handwriting
- **Learning:** the long-term aim is for the arm to improve by trial and error, with the learning running on a laptop.

## Hardware

| Part | Qty | Role |
|---|---|---|
| STM32F103C6T6 + ST-Link V2 | 1 | Main controller |
| NEMA 17 stepper | 4 (1+ used) | Base rotation (and possible heavy joints) |
| A4988 stepper driver | 1 | Base stepper driver |
| MG996R servo | 1 working | High-torque joint |
| MG90S servo | 3 | Wrist / gripper / writing-tool linkage |
| XL4016 buck converter @ 6 V | 1 | Servo power rail |
| 12 V 2 A adapter | 1 | Main supply |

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
| ✅ | Pick the architecture (stepper base + servos, gripper, tool changer) |
| ✅ | Order and receive the motors |
| 🔄 | Full CAD assembly in SolidWorks (base, links, gearboxes, tool changer) |
| ⬜ | Torque budget per joint for the 1 kg / 60 cm target |
| ⬜ | Print and assemble the base and first joints |
| ⬜ | STM32 firmware: stepper control (A4988), servo PWM, serial command interface |
| ⬜ | Inverse kinematics |
| ⬜ | Magnetic tool changer + automatic tool swapping |
| ⬜ | Pen tool, then the fine-writing tool (handwriting) |
| ⬜ | Position feedback and closed-loop control |
| ⬜ | Trial-and-error learning from the laptop |
| ⬜ | Write up the research paper |

## Build log

Progress notes go in [`docs/build-log.md`](docs/build-log.md).

## Author

**Urfan Zeynalov**: EEE student at ADA University, working on embedded systems and robotics.
[Portfolio](https://urfan-zeynalov.github.io/portfolio/) · [LinkedIn](https://linkedin.com/in/urfan-zeynalov-eng)

## License

[MIT](LICENSE)
