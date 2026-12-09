# Design Decisions

A running log of why things are the way they are.

| Decision | Choice | Why |
|---|---|---|
| End effector | Gripper, not a human-like hand | Simpler and stronger; other jobs handled by swappable tools |
| Base actuator | NEMA 17 stepper, centred in the base | Torque and precise rotation |
| Joint torque | Gearing instead of bigger servos | Bigger servos were too expensive |
| Base range | ±170°, no slip ring | Cuts cost and complexity for now |
| Servo power | XL4016 buck at 6 V | Cheaper than a UBEC |
| Stepper driver | A4988 | Already on hand; TMC2209 is a possible upgrade |
| Tool changing | Magnetic, with pogo-pin power/signal | Automatic tool swaps without manual wiring |
| Handwriting | Separate fine-writing tool (5-bar linkage, 2× MG90S) | The main arm is too coarse for notebook-size text |
| Gearboxes | Open question: options beyond planetary | Need precision plus torque |
