# Design Decisions

A running log of why things are the way they are.

| Decision | Choice | Why |
|---|---|---|
| Layout | Articulated arm (shoulder, elbow and wrist tilt up/down) | Preferred over a SCARA layout |
| End effector | Gripper, not a human-like hand | Simpler and stronger; other jobs handled by swappable tools |
| Base actuator | 28BYJ-48 on a turntable bearing, ~3:1 printed gears | Only two stepper drivers, and the shoulder and elbow need them; can be swapped for a NEMA 17 later |
| Shoulder and elbow | NEMA 17 through 30:1 cycloidal gearboxes | More torque than the earlier 25:1 plan |
| Gearbox design | Lev Hovhera's printable cycloidal drive | Uses only 608 bearings and M3 hardware already on hand |
| Elbow drive | Motor at the shoulder, GT2 belt to a 30:1 cycloidal at the elbow | Keeps the motor's weight off the arm. The gearbox must sit at the elbow: at the shoulder the belt would carry 293 N (rated 26 N), at the elbow about 13 N ([simulation](simulation/summary.md)) |
| Link lengths | Upper arm 30 cm, forearm 25 cm | About 60 cm reach with the wrist and tool |
| Link construction | Fully printed, each link split into two halves | Too long for the print bed in one piece |
| Link joint | Sleeve overlap, M3 bolts into heat-set inserts | Joins the halves and can be taken apart |
| Wrist | MG996R for pitch, 180° MG90S for roll | Angled grabs need an actuated wrist |
| Base range | ±170°, no slip ring | Cuts cost and complexity for now |
| Servo power | XL4016 buck at 6 V | Cheaper than a UBEC |
| Stepper driver | A4988 for now; 2× TMC2209 ordered | Already on hand; TMC2209s are quieter and set over UART |
| Tool changing | Magnetic, with pogo-pin power/signal | Automatic tool swaps without manual wiring |
| Handwriting | Separate fine-writing tool (5-bar linkage, 2× SG90) | The main arm is too coarse for notebook-size text; the linkage alone draws 7 mm letters to about 0.7 mm in simulation |
| Gripper actuator | Undecided | An SG90 only just holds a full can (0.99× vs 1.5× needed); MG90S servos are on order |
| Order of work | Handwriting first, tool changer if time allows | Get one demo working first |
| Counterbalance spring | Not in this version | Simulation shows it is the biggest single payload gain (shoulder 0.39 → 0.85 kg moving at 30 cm), so it is first in line for the next version |
| Controller | STM32F103C8T6 Blue Pill; first motion tests on an Arduino Uno | Get the arm moving first, then move to the STM32 |
| Position feedback | 4× AS5600 magnetic encoders through a TCA9548A I2C mux | The AS5600s share one I2C address |
| Driver cooling | 40 mm 12 V fans (4010) inside the base | The stepper drivers sit in the closed base and need airflow to run near their current limit |
| Safety | Emergency stop and SSD1306 OLED screen on the front of the base | Easy to reach |
