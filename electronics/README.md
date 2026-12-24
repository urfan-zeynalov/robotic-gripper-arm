# Electronics

- `schematics/`: wiring diagrams and KiCad files
- `datasheets/`: datasheets for the motors, drivers and regulators

## Power rails
- 12 V in (5 A adapter): A4988 / NEMA 17, base cooling fans
- 6 V (XL4016 buck): servos
- 3.3 V: STM32 logic

Keep servo, stepper and logic grounds tied at one point.
