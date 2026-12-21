# Design Decisions

A running log of why things are the way they are.

| Decision | Choice | Why |
|---|---|---|
| Layout | Articulated arm (shoulder, elbow and wrist tilt up/down) | Preferred over a SCARA layout |
| End effector | Gripper, not a human-like hand | Simpler and stronger; other jobs handled by swappable tools |
| Base actuator | 28BYJ-48 on a turntable bearing, ~3:1 printed gears | Only two stepper drivers, and the shoulder and elbow need them; can be swapped for a NEMA 17 later |
| Shoulder and elbow | NEMA 17 through 30:1 cycloidal gearboxes | More torque than the earlier 25:1 plan |
| Gearbox design | Lev Hovhera's printable cycloidal drive | Uses only 608 bearings and M3 hardware already on hand |
| Elbow drive | Motor at the shoulder, GT2 belt to the elbow | Keeps the motor's weight off the moving arm |
| Link lengths | Upper arm 30 cm, forearm 25 cm | About 60 cm reach with the wrist and tool |
| Link construction | Fully printed, each link split into two halves | Too long for the print bed in one piece |
| Link joint | Sleeve overlap, M3 bolts into heat-set inserts | Joins the halves and can be taken apart |
| Wrist | MG996R for pitch, 180° MG90S for roll | Angled grabs need an actuated wrist |
| Base range | ±170°, no slip ring | Cuts cost and complexity for now |
| Servo power | XL4016 buck at 6 V | Cheaper than a UBEC |
| Stepper driver | A4988 | Already on hand; TMC2209 is a possible upgrade |
| Tool changing | Magnetic, with pogo-pin power/signal | Automatic tool swaps without manual wiring |
| Handwriting | Separate fine-writing tool (5-bar linkage, 2× MG90S) | The main arm is too coarse for notebook-size text |
| Order of work | Handwriting first, tool changer if time allows | Get one demo working first |
| Counterbalance spring | Postponed | Left for a later version |
| Safety | Emergency stop and screen on the front of the base | Easy to reach |
