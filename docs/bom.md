# Bill of Materials

## Actuators

| Part | Qty on hand | Planned use | Notes |
|---|---|---|---|
| NEMA 17 stepper (17HS4401S) | 4 | Shoulder and elbow | 2 spare; one could replace the base motor later |
| 28BYJ-48 stepper + ULN2003 board | 1 | Base rotation | Base is designed so a NEMA 17 can replace it |
| MG996R servo | 1 | Wrist pitch | A second one died |
| MG90S servo, 180° | 1 | Wrist roll | |
| Gripper servo | — | Gripper | To be confirmed |
| SG90 servo | 2 | Pen tool (5-bar linkage) | |
| MG90S servo, 180° | 6 | Ordered, not yet arrived | Gripper and spares |

## Electronics

| Part | Qty | Notes |
|---|---|---|
| STM32F103C8T6 (Blue Pill) | 2 | Main controller |
| STM32F103C6T6 board | 1 | Spare |
| Arduino Uno R3 | 1 | First motion tests, before moving to the STM32 |
| ST-Link V2 | 2 | Programmer / debugger |
| A4988 stepper driver | 2 | Shoulder and elbow |
| TMC2209 stepper driver | 2 | Ordered, not yet arrived | Quieter, UART; possible A4988 upgrade |
| 4010 fan, 12 V | 4 | Ordered, not yet arrived | Inside the base, cooling the stepper drivers |
| PCA9685 servo driver | 1 | Optional |
| XL4016 buck converter | 3 | One set to 6 V for the servo rail |
| 12 V 5 A adapter | 1 | Main supply |
| AS5600 magnetic encoder | 4 | For joint position feedback |
| TCA9548A I2C multiplexer | 2 | AS5600 boards share one I2C address |
| Limit switch | 3 | Homing |
| Emergency stop button, 19 mm | 1 | Front of the base |
| 0.96" SSD1306 OLED | 3 | One available for the screen on the front of the base |

## Mechanical

| Part | Qty | Notes |
|---|---|---|
| 6-inch turntable bearing (lazy Susan) | 2 | Base rotation |
| 608ZZ bearing | 20 | 2 per cycloidal gearbox |
| M2 / M2.5 / M3 heat-set inserts | 200 | Gearboxes and link joints |
| M3 socket screws, 6–30 mm | kit | |
| GT2 belt | — | Shoulder-mounted motor to elbow |
| PETG filament | — | Printed parts |
| Magnets + pogo pins | — | Magnetic tool changer |

## Not included (for now)

- Slip ring: base limited to about ±170°
- Shoulder counterbalance spring: postponed
