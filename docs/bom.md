# Bill of Materials

## Actuators

| Part | Qty on hand | Planned use | Notes |
|---|---|---|---|
| NEMA 17 stepper | 4 | Base rotation; extras for heavy joints | Base motor sits in the centre of the base |
| MG996R servo | 1 | Highest-torque servo joint | A second one broke; not available locally |
| MG90S servo | 3 | Wrist, gripper, fine-writing linkage | 2 reserved for the fine-writing tool |
| 9 g plastic servo | 2 | Probably unused | |

## Electronics

| Part | Qty | Notes |
|---|---|---|
| STM32F103C6T6 board | 1 | Main controller |
| ST-Link V2 | 1 | Programmer / debugger |
| A4988 stepper driver | 1 | Using this instead of the planned TMC2209 for now |
| XL4016 buck converter | 1 | Set to 6 V for the servo rail (instead of a UBEC) |
| 12 V 2 A adapter | 1 | Main supply |
| DC jack connectors, headers | — | |

## Mechanical

| Part | Notes |
|---|---|
| 3D-printed parts | Local print service; design for minimal filament |
| Gears / gearboxes | Used instead of larger servos to get torque |
| Magnets + pogo pins | For the magnetic tool changer |

## Not included (for now)

- Slip ring: base limited to about ±170°
