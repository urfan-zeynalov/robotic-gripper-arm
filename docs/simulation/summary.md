# Robot arm simulation: design of 22 Dec 2026

config.yaml is now the single source of truth for this design (the old one is in config_previous.yaml, the old summary and plots in outputs/previous_run/). Every estimated value is tagged ASSUMED in config.yaml and listed in full in section A at the end of this file. Margin = available / needed torque; under 1.5x is FAIL.

## 1. Assumptions that matter most

The full list (every ASSUMED value) is section A. These are the ones that move the answers the most:

- **Shoulder torque model:** 17HS4401S at 0.40 N*m holding, A4988 set to 1.5 A (heatsink needed), microstepping gives 0.707 x holding torque, printed cycloidal efficiency 0.75. Together that is 5.6 N*m at the shoulder.
- **Link mass:** PETG box section 40 x 30 mm, 2.4 mm walls, 20% infill: upper arm 260 g, forearm 229 g.
- **Elbow gearbox at the elbow:** 260 g sitting 30 cm out (needed for the belt; see section 3).
- **Gripper:** 115 mm from the wrist pitch axis to the jaw centre, 70 g, rubber pads with friction 0.5, a full can is 380 g.
- **28BYJ-48 backlash:** 1.5 deg at its own shaft (no datasheet value exists; hobby measurements say 1 to 3 deg). With 0.3 deg in the printed spur gears this gives 0.8 deg at the base.
- **Servo holding:** a servo can hold half its stall torque for minutes without overheating.

## 2. Headline

The new layout reaches 66 cm and the wrist now has its full +/-90 deg, but two parts can't meet the targets: the shoulder and the 28BYJ-48 base.

- **Shoulder:** the weakest joint by far. Lifting 500 g only works holding still at 30 cm (1.68x). Moving at 40 deg/s it manages 0.39 kg at 30 cm and 0.09 kg at 45 cm, and nothing at full reach. The 1 kg target is out of reach without a counterbalance spring.
- **Base:** the 28BYJ-48 through 3:1 tops out at 29 deg/s with no load (datasheet), and with 500 g at 45 cm it keeps a 1.5x margin only up to about 11 deg/s and 4 deg/s^2, so a 90 deg turn takes about 11 s. 40 and 60 deg/s are impossible.
- **Handwriting:** the base is also what spoils it. Its 0.8 deg of play gives 3.0 mm error on 7 mm letters. Closing the base loop on its AS5600 brings that to 0.9 mm. The direct-drive MG996R sets a 0.61 mm floor of its own (5 us deadband = 0.45 deg at the pen), so 0.5 mm isn't reachable by the arm writing alone.
- **Elbow belt:** with the gearbox at the shoulder the 6 mm GT2 would carry 293 N (Gates working tension 26 N), so the gearbox has to go at the elbow, where the belt carries 13 N.
- **Elbow, wrist pitch and wrist roll:** all pass every case. The elbow is at 2.1x or better, the wrist pitch at 1.7x with 500 g held level, and the roll at 2.1x or better.
- **Power:** 12 V 5 A is enough in normal use (3.0 A moving) but has only 1.08x if every motor and servo stalls at once (4.6 A).

## 3. Elbow: where the gearbox must sit

If the cycloidal sits at the shoulder, the belt carries the gearbox output torque. The worst elbow torque with 500 g is 1.86 N*m, which on a 20T GT2 pulley (6.4 mm radius) is **293 N** of belt tension, and up to 838 N if the joint jams. A 6 mm GT2 belt's recommended working tension is 26 N (Gates) and it breaks at about 1030 N. Even 80T printed pulleys only bring it down to 73 N. **It can't work.**

With the gearbox at the elbow (simulated as the working option), the belt carries motor torque: 13 N needed and 39 N if the joint jams, on 20T pulleys. 36T pulleys would bring the jam case to 22 N, under the working tension. The cost is 260 g (assumed) at the elbow, which takes about 0.13 kg off the shoulder's moving payload at 30 cm compared with the lighter shoulder-mounted layout.

## 4. What changed vs the last run (16 Dec, 3x NEMA 17 + 36:1, 2:1 wrist)

Same poses as last time, payload in kg (moving / holding):

| Pose | Last run | Now | |
|---|---|---|---|
| Pick at 30 cm, gripper down | 0.82 / 2.09 | 0.39 / 0.64 | worse |
| Pick at 45 cm, gripper down | 0.36 / 1.23 | 0.09 / 0.26 | worse |
| Hold 30 cm out, 25 cm up | 1.03 / 2.31 | 0.59 / 0.87 | worse |
| Full reach, horizontal | 0.12 / 0.61 | 0.00 / 0.09 | worse |

Part of this drop is the better motor model, not the design. The old run used 0.45 N*m x 36:1 with no microstepping loss; the new run uses the 17HS4401S's 0.40 N*m x 30:1, the A4988 at 1.5 A (88% of 1.7 A) and the 0.707 microstepping factor. Shoulder holding torque fell from 12.2 to 5.6 N*m: the new parts alone would take it to 9.0 N*m, and the more realistic motor model takes it the rest of the way. Moving torque now comes from a real torque-speed curve instead of a flat 60%, which is kinder at 40 deg/s.

**Got better**
- Wrist pitch travel: +/-45 deg to +/-90 deg (direct drive). Straight-down picks from the table now reach 148 to 546 mm from the base (was 134 to 456 mm).
- Reach with the gripper: 665 mm (was 630 mm; the longer gripper is assumed), above the 60 cm target. Highest point 815 mm.
- Elbow: big margin everywhere (2.1x to 6.8x).
- New checks that pass: link sleeve joints in bending (10x or more), every part fits the M200 bed, pin map with no conflicts.

**Got worse**
- Shoulder payload: roughly halved (table above).
- Handwriting, 7 mm letters: 0.55 mm to 2.97 mm, because of the 28BYJ-48's play. The no-backlash floor went from 0.33 mm to 0.61 mm because the wrist servo's deadband now reaches the pen without the 2:1 reduction.
- Tool changer (later): with the longer gripper, magnets now need 35 N sideways (was 26 N; you have 15 N), and on a 70 mm rack the docked gripper's tip touches the table, so the rack needs to be about 80 mm high.

**No longer works**
- Base speed: 40 and 60 deg/s (28BYJ-48 maximum 29 deg/s unloaded, about 11 deg/s with 500 g at 45 cm).
- 500 g at 45 cm or at full reach, moving or holding; 1 kg anywhere while moving.
- The elbow cycloidal at the shoulder driving through the belt.
- 7 mm letters within 0.5 mm.
- An SG90 gripper holding a full can: 0.99x held, needs 1.5x.
- The MG90S on wrist roll: your notes say your MG90S servos are dead, but the brief still lists one for the roll. The torque check passes for an MG90S, and an SG90 would also pass (0.18 N*m vs 0.05 needed, 3.6x). Counting servos: roll + gripper + 2x pen = 4 small servos, and you have 2 working SG90s.

## 5. Ranked changes, cheapest first

Moving payload numbers are at 30 cm / 45 cm with the gripper down.

1. **Gearbox at the elbow (no cost, already in config.yaml).** The only layout the belt survives (section 3).
2. **Base limits in firmware (no cost, done).** The firmware now caps base speed at 10 deg/s and acceleration at 4 deg/s^2, so the 28BYJ-48 doesn't skip steps. Everything else still runs at 40/60 deg/s.
3. **Close the base loop on its AS5600 for writing (no cost; the encoder is already planned).** 7 mm letters: 2.97 mm to 0.90 mm.
4. **Grippier pads on the gripper (pennies).** Silicone or rubber with friction 0.8 instead of 0.5 takes the SG90 can grip from 0.99x to about 1.6x. V-shaped jaws that cradle the can help more and cost nothing.
5. **A4988 at 1.7 A with heatsinks and a fan.** 0.39 / 0.09 kg to 0.53 / 0.17 kg. Halving acceleration to 90 deg/s^2 instead gives 0.45 / 0.13 kg.
6. **A shoulder counterbalance spring (a few dollars; you said no spring in this version).** Cancelling 80% of the arm's own weight: 0.85 / 0.49 kg moving, 1.14 / 0.73 kg holding. This is the biggest single gain. With the A4988 at 1.7 A and 90 deg/s^2 as well: 1.07 / 0.66 kg, so 1 kg at 30 cm becomes reachable.
7. **NEMA 17 base (the third NEMA 17 from the old design, plus a third A4988, about $2).** Base torque goes from 0.09 to 0.67 N*m: 40 deg/s with 500 g at 30 cm passes (1.9x), and handwriting improves to 1.26 mm (0.91 mm with the AS5600 loop). It needs the spare pins PB8/PB9/PB3, and worst-case current rises to 5.0 A, the adapter's limit.
8. **Letters with the 5-bar pen tool instead of the arm.** The 2x SG90 linkage alone draws 7 mm letters at 0.71 mm. But a still arm wanders 2.5 mm on the 28BYJ base because paper drag pushes it through its play. With the NEMA base plus a felt friction pad on the turntable (about 0.12 N*m, which the 28BYJ-48 can't overcome), the wander drops to 0.44 mm, about 1.15 mm in total.
9. **Two more small servos (MG90S, about $3 each).** These fill the roll / gripper / pen count. A servo with about 2 us deadband on the wrist would lower the 0.61 mm writing floor.
10. **Bigger shoulder reduction or stronger motor (36:1, or a 48 mm NEMA 17).** 36:1 alone gives 0.59 / 0.22 kg.

## 6. Electronics answers

- **5 V for the 28BYJ-48:** use your second XL4016 set to 5.0 V, fed from the 12 V adapter. Don't take it from the 6 V servo rail (the 5 V coils draw about 20% more current and run hot at 6 V) or from the Blue Pill's 5 V pin or USB. The motor draws about 0.16 A.
- **Third XL4016:** 5 V for the logic (Blue Pill 5 V pin, AS5600s, TCA9548A, OLED, A4988 logic at 3.3 V from the Blue Pill), fed from 12 V *before* the e-stop. The controller then keeps running, shows the stop on the OLED and keeps the encoder readings.
- **E-stop wiring:** put NC contact 1 in the 12 V feed to the motor side: both A4988 VMOT pins, the 6 V servo XL4016 and the 5 V base XL4016. Wire NC contact 2 to PA7 (pull-up; it reads high when pressed) so the firmware disables the drivers and stops. Worst-case current through NC1 is about 4.5 A, and cheap 19 mm e-stops are often rated near 3 A DC. Check the label. If it's under 5 A, let NC1 switch a 12 V relay or a MOSFET that carries the current. The firmware now checks PA7 during every move.
- **When the e-stop cuts power, the arm can drop.** A 30:1 printed cycloidal is usually back-drivable. Expect the shoulder to sag unless a spring holds it.
- **Grounds:** tie them at one point at the adapter's negative terminal, as you planned. Put 100 uF across each A4988's VMOT and about 1000 uF on the 6 V servo rail.
- **SG90 at 6 V:** TowerPro rates the SG90 for 4.8 V. Most run at 6 V, but some burn out.
- **Uno R3 first tests:** the pin map below is for the Blue Pill. The A4988 and ULN2003 inputs work at either 3.3 V or 5 V logic.

## 7. Files

- **config.yaml:** the design, with every value tagged.
- **outputs/1_workspace.png:** reach, including the gripper-pointing-down zone.
- **outputs/2_payload_map.png:** payload everywhere, holding and moving, gripper down and level.
- **outputs/3_torque_vs_speed.png:** available vs needed torque against speed for every joint, and the NEMA base option.
- **outputs/4_options_and_belt.png:** what each change does to payload, and belt tension against pulley size.
- **outputs/5_handwriting_error.png, 6_handwriting_samples.png, 7_writing_precision_map.png:** handwriting error.
- **outputs/8_toolchange_joints.png, toolchange.gif:** the later tool changer.
- **outputs/results.json:** every number.
- **firmware/:** regenerated arm_config.h, base speed limits, and stm32/hal_stm32.c rewired to this pin map with the ULN2003 half-step drive and the e-stop check. It is still untested on hardware; it compiles on the PC and passes a syntax check against stub STM32 headers.

Datasheet sources: [17HS4401S](https://datasheetspdf.com/datasheet/17HS4401S.html), [28BYJ-48](https://cdn.shopify.com/s/files/1/0015/7571/4865/files/datasheet_28BYJ-48.pdf), [GT2 belt tension (Gates table)](https://fab.cba.mit.edu/classes/865.21/topics/mechanical_design/reference/BeltTensileProperties.pdf), [MG996R](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/f2017/kmv48_rp625/kmv48_rp625/kmv48_rp625/MG996RTowerPro.pdf), [SG90](https://tams.informatik.uni-hamburg.de/lehre/2023ss/vorlesung/es/doc/sg90.pdf). The A4988 current limits (about 1 A without cooling, 2 A with) are Pololu's published figures. The XL4016 8 A rating is the common module rating.

_Tables generated by run_all.py on 2026-12-22 10:26._

## A. Every assumption (102 values marked ASSUMED in config.yaml)

Replace these with measurements when you have them, then rerun.

| Value | Used | Why / note |
|---|---|---|
| `geometry.shoulder_height` | 150 | shoulder axis above the table (lazy Susan + base gears + shoulder bracket) |
| `geometry.shoulder_forward` | 0 | shoulder axis on the base axis |
| `geometry.interface_from_pitch` | 45 | wrist pitch axis -> tool mounting face (MG996R direct + MG90S roll stack) |
| `tools.gripper.tcp_from_pitch` | 115 | roll servo + jaws long enough for a 66 mm can |
| `tools.gripper.mass` | 70 | SG90 (9 g) + printed parallel jaws + pads |
| `tools.gripper.com_from_pitch` | 75 |  |
| `tools.gripper.max_opening` | 75 | drink can is ~66 mm [you]; 75 gives clearance |
| `tools.gripper.min_opening` | 0 | closes fully for small parts |
| `tools.gripper.roll_payload_offset` | 10 | mm the payload's centre of mass sits off the roll axis |
| `tools.pen.tcp_from_pitch` | 100 |  |
| `tools.pen.mass` | 60 | 5-bar linkage + 2x SG90 (9 g each) + sprung pen |
| `tools.pen.com_from_pitch` | 60 |  |
| `tools.pen.spring_force_full` | 1.5 | N at full travel (carried over, you OK'd it before) |
| `tools.pen.spring_travel` | 5 | mm |
| `tools.pen.write_compression` | 2.5 | mm the spring is pushed in while writing |
| `tools.pen.paper_friction` | 0.3 | ballpoint on paper |
| `pen_five_bar.base_spacing` | 20 | mm between the two servo shafts |
| `pen_five_bar.proximal` | 25 | mm, servo horn links |
| `pen_five_bar.distal` | 35 | mm, links that meet at the pen |
| `pen_five_bar.work_centre` | [0, 45] | mm, where the letters are drawn (in front of the servos) |
| `pen_five_bar.link_play` | 0.1 | mm play in each printed pin joint (3 joints in the chain) |
| `links.outer_height` | 40 | mm, rectangular box section (bending plane) |
| `links.outer_width` | 30 | mm |
| `links.wall` | 2.4 | mm (6 perimeters at 0.4 mm) |
| `links.infill` | 0.20 | of the inside volume |
| `links.end_fittings` | 45 | g per link: bearing seats / pulley bosses at the ends |
| `links.sleeve_wall` | 2.4 | mm wall of the inner (male) half |
| `links.bolt_spacing_axial` | 25 | mm between the staggered top and bottom bolt rows |
| `links.insert_pullout` | 400 | N per M3 heat-set insert in PETG (conservative) |
| `links.petg_strength` | 30 | MPa, printed PETG tensile, along the layers |
| `links.petg_bearing` | 25 | MPa allowed bearing stress at a bolt hole |
| `links.petg_modulus` | 1800 | MPa, printed PETG |
| `masses.elbow_joint_gearbox_at_elbow` | 260 | 30:1 PETG cycloidal + 2x 608 + housing + input pulley at the elbow |
| `masses.elbow_joint_gearbox_at_shoulder` | 70 | just the elbow pulley, shaft and bearings |
| `masses.wrist_assembly` | 115 | MG996R 55 g [datasheet] + MG90S 13 g + brackets/horns |
| `masses.wrist_com_from_pitch` | 15 |  |
| `masses.changer_plate` | 0 | tool changer not fitted yet [you]; a plate adds ~50 g |
| `masses.drink_can` | 380 | full 330-355 ml can, g |
| `steppers.17hs4401s.mass` | 280 |  |
| `steppers.17hs4401s.dynamic_factor` | 0.9 | losses at speed (chopper, iron) beyond the simple model |
| `steppers.28byj48.backlash` | 1.5 | deg at the 28BYJ-48 output shaft (hobby measurements 1-3 deg; measure yours) |
| `steppers.28byj48.mass` | 35 |  |
| `drivers.a4988.current_set` | 1.5 | A peak per phase, set with Vref (needs heatsink + airflow) |
| `drivers.uln2003.drop` | 0.9 | V across the Darlington |
| `joints.base.efficiency` | 0.90 | printed spur pair |
| `joints.base.microsteps` | 2 | half-step drive on the ULN2003 (A4988 option: 16) |
| `joints.base.gear_backlash` | 0.3 | printed spur gears, deg at the base output |
| `joints.base.friction_torque` | 0.03 | 6-inch lazy Susan drag, N*m |
| `joints.base.turntable_inertia` | 0.003 | kg*m^2 of the rotating base, bracket, shoulder motor and elbow motor |
| `joints.shoulder.efficiency` | 0.75 | printed cycloidal |
| `joints.shoulder.backlash` | 0.3 | printed cycloidal (same default as before) |
| `joints.shoulder.limits` | [0, 180] | 0 = upper arm horizontal forward |
| `joints.elbow.efficiency` | 0.75 |  |
| `joints.elbow.motor_pulley_teeth` | 20 | GT2 |
| `joints.elbow.elbow_pulley_teeth` | 20 | GT2 |
| `joints.elbow.belt_efficiency` | 0.95 |  |
| `joints.elbow.belt_short_term_limit` | 100 | N, ~10% of break: fine for short peaks, shortens belt life |
| `joints.elbow.belt_coupled_to_shoulder` | true | motor fixed to the shoulder bracket (not the upper arm), |
| `joints.elbow.backlash` | 0.3 | printed cycloidal |
| `joints.elbow.limits` | [-150, 150] | 0 = forearm in line |
| `joints.wrist_pitch.backlash` | 0.5 | MG996R internal gear play |
| `servos.mg996r.travel` | 180 | deg for 500..2500 us |
| `servos.mg996r.idle_current` | 0.01 |  |
| `servos.mg90s_180.deadband_us` | 5 |  |
| `servos.mg90s_180.stall_current` | 0.70 |  |
| `servos.mg90s_180.moving_current` | 0.25 |  |
| `servos.mg90s_180.idle_current` | 0.01 |  |
| `servos.sg90.gear_backlash` | 1.0 | deg, plastic gears |
| `servos.sg90.stall_current` | 0.65 |  |
| `servos.sg90.moving_current` | 0.20 |  |
| `servos.sg90.idle_current` | 0.01 |  |
| `gripper.mechanism` | rack_pinion | one pinion, two racks, parallel jaws |
| `gripper.pad_friction` | 0.5 | rubber pad on a painted can |
| `gripper.grip_duty_fraction` | 0.5 | fraction of stall torque a servo can hold for minutes without overheating |
| `electronics.buck_continuous` | 5 | realistic without extra heatsinking |
| `electronics.buck_efficiency` | 0.90 |  |
| `electronics.logic_current` | 0.12 | A at 5 V: Blue Pill ~40 mA + 4x AS5600 (6.5 mA [datasheet]) + TCA9548A + OLED ~20 mA + A4988 logic |
| `electronics.encoder_locations` | [base, shoulder, elbow, spare] | on the joint outputs |
| `electronics.encoder_noise` | 0.05 | deg after averaging |
| `electronics.estop_contact_rating` | 3 | A DC per contact on a cheap 19 mm e-stop (check the label) |
| `motion.acceleration` | 180 | deg/s^2 (carried over, you OK'd it before) |
| `motion.base_speed_max` | 10 | deg/s, set from this run: the 28BYJ-48 base keeps 1.5x with 500 g at 45 cm |
| `motion.base_accel_max` | 4 | deg/s^2, set from this run (same case). Raise both for a NEMA 17 base |
| `motion.linear_speed` | 20 | mm/s for straight-line moves (writing, docking) |
| `motion.safe_height` | 120 | TCP height for travel moves |
| `handwriting.pen_lift` | 5 | mm |
| `handwriting.max_pen_tilt` | 30 |  |
| `handwriting.microstep_error` | 0.05 | fraction of a full step |
| `homing.switch_repeatability` | 0.1 | mm at the lever |
| `homing.switch_radius` | 30 | mm from the joint axis |
| `homing.switch_at` |  |  |
| `homing.ready` | [250, 0, 120] |  |
| `tool_changer.plate_radius` | 20 |  |
| `tool_changer.pogo_pins` | 4 |  |
| `tool_changer.pogo_force_each` | 0.5 |  |
| `tool_changer.cone_capture` | 4 |  |
| `rack.base_angle` | 135 |  |
| `rack.radius` | 200 |  |
| `rack.height` | 70 | raised from 50 to 70 mm after the last run |
| `rack.slot_spacing` | 60 |  |
| `rack.insert_travel` | 40 |  |
| `rack.release_lift` | 15 |  |

Derived from the assumptions above: upper arm link 260 g, forearm link 229 g (PETG box section); base backlash 0.80 deg at the output (spur 0.3 + 28BYJ-48 1.5 / 3); gripper pinion radius 11.9 mm.

Model choices: the 17HS4401S loses torque with speed from back-EMF and coil inductance at 12 V (A4988 at 1.5 A; microstepping gives 0.707 x holding torque); the 28BYJ-48 falls in a straight line from the datasheet's 34.3 mN*m at 120 Hz to zero at 1000 Hz; servos use datasheet stall torque, falling linearly to zero at their no-load speed; printed parts are rigid apart from the link sag figure. Mid-band stepper resonance, missed steps and link flex while writing are not simulated.

## B. Warnings from the run

- base: margin under 1.5x in 4 of 7 cases (e.g. 500 g, 30 cm, gripper down, moving 40 deg/s).
- shoulder: margin under 1.5x in 6 of 7 cases (e.g. 500 g, 30 cm, gripper down, moving 40 deg/s).
- Base: the 28BYJ-48 through 3:1 tops out at about 29 deg/s with no load (datasheet 1000 Hz), so 60 and 40 deg/s are out of reach.
- Elbow belt with the gearbox at the shoulder: 293 N in a 6 mm GT2 on 20T pulleys (Gates working tension 26 N, break 1030 N). The gearbox has to sit at the elbow.
- Gripper: one SG90 holds a 380 g can at 0.99x (needs 1.5x) with a pinion big enough for a 75 mm opening.
- Power: everything stalled at once draws 4.6 A from the 12 V 5 A adapter (1.08x margin).

## C. Torque at every joint

Needed = gravity, plus inertia x 180 deg/s^2 when moving. Available = motor curve x ratio x efficiency at that speed, capped by the 9.5 N*m cycloidal strength; servos = datasheet stall torque at 6 V.

### Base (28BYJ-48 + 3:1 spur)

| Case | Needed (N*m) | Available (N*m) | Margin | |
|---|---|---|---|---|
| 500 g, 30 cm, gripper down, holding | 0.030 | 0.093 | 3.09 | OK |
| 500 g, 30 cm, gripper down, moving 40 deg/s | 0.319 | 0.000 | 0.00 | **FAIL** |
| 500 g, 45 cm, gripper down, moving 40 deg/s | 0.633 | 0.000 | 0.00 | **FAIL** |
| 500 g, 45 cm, gripper level, holding | 0.030 | 0.093 | 3.09 | OK |
| 1000 g, 30 cm, gripper down, moving 40 deg/s | 0.460 | 0.000 | 0.00 | **FAIL** |
| empty, full reach, moving 60 deg/s | 0.463 | 0.000 | 0.00 | **FAIL** |
| 500 g, full reach, holding | 0.030 | 0.093 | 3.09 | OK |

### Shoulder (17HS4401S + 30:1 cycloidal)

| Case | Needed (N*m) | Available (N*m) | Margin | |
|---|---|---|---|---|
| 500 g, 30 cm, gripper down, holding | 3.341 | 5.614 | 1.68 | OK |
| 500 g, 30 cm, gripper down, moving 40 deg/s | 3.729 | 5.053 | 1.35 | **FAIL** |
| 500 g, 45 cm, gripper down, moving 40 deg/s | 5.474 | 5.053 | 0.92 | **FAIL** |
| 500 g, 45 cm, gripper level, holding | 4.292 | 5.614 | 1.31 | **FAIL** |
| 1000 g, 30 cm, gripper down, moving 40 deg/s | 5.365 | 5.053 | 0.94 | **FAIL** |
| empty, full reach, moving 60 deg/s | 3.618 | 4.910 | 1.36 | **FAIL** |
| 500 g, full reach, holding | 6.431 | 5.614 | 0.87 | **FAIL** |

### Elbow (17HS4401S + GT2 belt + 30:1 cycloidal at the elbow)

| Case | Needed (N*m) | Available (N*m) | Margin | |
|---|---|---|---|---|
| 500 g, 30 cm, gripper down, holding | 0.787 | 5.334 | 6.77 | OK |
| 500 g, 30 cm, gripper down, moving 40 deg/s | 1.067 | 4.800 | 4.50 | OK |
| 500 g, 45 cm, gripper down, moving 40 deg/s | 1.763 | 4.800 | 2.72 | OK |
| 500 g, 45 cm, gripper level, holding | 1.624 | 5.334 | 3.28 | OK |
| 1000 g, 30 cm, gripper down, moving 40 deg/s | 1.761 | 4.800 | 2.73 | OK |
| empty, full reach, moving 60 deg/s | 0.882 | 4.664 | 5.29 | OK |
| 500 g, full reach, holding | 2.593 | 5.334 | 2.06 | OK |

### Wrist pitch (MG996R direct, 6 V)

| Case | Needed (N*m) | Available (N*m) | Margin | |
|---|---|---|---|---|
| 500 g, 30 cm, gripper down, holding | 0.000 | 1.080 | no load | OK |
| 500 g, 30 cm, gripper down, moving 40 deg/s | 0.022 | 0.979 | 44.32 | OK |
| 500 g, 45 cm, gripper down, moving 40 deg/s | 0.022 | 0.979 | 44.32 | OK |
| 500 g, 45 cm, gripper level, holding | 0.632 | 1.080 | 1.71 | OK |
| 1000 g, 30 cm, gripper down, moving 40 deg/s | 0.043 | 0.979 | 22.84 | OK |
| empty, full reach, moving 60 deg/s | 0.070 | 0.929 | 13.32 | OK |
| 500 g, full reach, holding | 0.632 | 1.080 | 1.71 | OK |

### Wrist roll (MG90S direct, 6 V)

| Case | Needed (N*m) | Available (N*m) | Margin | |
|---|---|---|---|---|
| 500 g, 30 cm, gripper down, holding | 0.049 | 0.216 | 4.40 | OK |
| 500 g, 30 cm, gripper down, moving 40 deg/s | 0.049 | 0.204 | 4.16 | OK |
| 500 g, 45 cm, gripper down, moving 40 deg/s | 0.049 | 0.204 | 4.16 | OK |
| 500 g, 45 cm, gripper level, holding | 0.049 | 0.216 | 4.40 | OK |
| 1000 g, 30 cm, gripper down, moving 40 deg/s | 0.098 | 0.204 | 2.08 | OK |
| empty, full reach, moving 60 deg/s | 0.000 | 0.199 | no load | OK |
| 500 g, full reach, holding | 0.049 | 0.216 | 4.40 | OK |

### Base option: NEMA 17 (17HS4401S + A4988) through the same 3:1 gears

| Case | Needed (N*m) | Available (N*m) | Margin | |
|---|---|---|---|---|
| 500 g, 30 cm, gripper down, holding | 0.030 | 0.674 | 22.46 | OK |
| 500 g, 30 cm, gripper down, moving 40 deg/s | 0.319 | 0.606 | 1.90 | OK |
| 500 g, 45 cm, gripper down, moving 40 deg/s | 0.633 | 0.606 | 0.96 | **FAIL** |
| 500 g, 45 cm, gripper level, holding | 0.030 | 0.674 | 22.46 | OK |
| 1000 g, 30 cm, gripper down, moving 40 deg/s | 0.460 | 0.606 | 1.32 | **FAIL** |
| empty, full reach, moving 60 deg/s | 0.463 | 0.606 | 1.31 | **FAIL** |
| 500 g, full reach, holding | 0.030 | 0.674 | 22.46 | OK |

## D. Payload

Largest payload with the shoulder, elbow and wrist pitch all at >= 1.5x margin. The base is left out (with the 28BYJ-48 it can't reach 40 deg/s at any payload; see E).

| Pose | Holding still | Moving at 40 deg/s |
|---|---|---|
| 30 cm out, gripper down at the table | 0.64 kg (shoulder) | 0.39 kg (shoulder) |
| 45 cm out, gripper down at the table | 0.26 kg (shoulder) | 0.09 kg (shoulder) |
| 30 cm out, gripper level at shoulder height | 0.58 kg (wrist_pitch) | 0.50 kg (wrist_pitch) |
| 45 cm out, gripper level at shoulder height | 0.38 kg (shoulder) | 0.20 kg (shoulder) |
| Full reach, everything horizontal | 0.09 kg (shoulder) | 0.00 kg (shoulder) |

Gripper (1x SG90, rack and pinion, pinion 11.9 mm so the jaws open 75 mm): squeeze 3.7 N per jaw held for minutes (7.4 N at stall). A 380 g can needs 5.6 N per jaw at 1.5x with rubber pads (friction 0.5). Margin 0.99x held, 1.99x at stall: **FAIL**. With an 8 mm pinion the grip is 1.48x but the jaws only open 50 mm. A friction grip on the can at 1.5x needs a servo of about 0.27 N*m stall (the MG996R has 1.08).

- Share of the reachable area where 500 g / 1 kg works, gripper pointing down / holding still: 27% / 17%
- Share of the reachable area where 500 g / 1 kg works, gripper pointing down / moving at 40 deg/s: 21% / 12%
- Share of the reachable area where 500 g / 1 kg works, gripper level / holding still: 41% / 0%
- Share of the reachable area where 500 g / 1 kg works, gripper level / moving at 40 deg/s: 2% / 0%

## E. Speed

Fastest joint speed that still keeps a 1.5x torque margin, with 500 g at 30 cm (gripper down): accelerating at 180 deg/s^2, and cruising at constant speed.

| Joint | Torque at 40 / 60 deg/s (N*m) | Accelerating | Cruising |
|---|---|---|---|
| base, 28BYJ-48 through 3:1 | 0.000 / 0.000 | none: not enough torque at 180 deg/s^2 | 16.5 deg/s |
| base option: NEMA 17 through 3:1 | 0.606 / 0.606 | >150 deg/s | >150 deg/s |
| shoulder, 17HS4401S + 30:1 | 5.053 / 4.910 | none: not enough torque at 180 deg/s^2 | 59.0 deg/s |
| elbow, 17HS4401S + belt + 30:1 | 4.800 / 4.664 | 96.0 deg/s | 104.5 deg/s |
| wrist pitch, MG996R direct | 0.979 / 0.929 | >150 deg/s | >150 deg/s |
| wrist roll, MG90S direct | 0.204 / 0.199 | >150 deg/s | >150 deg/s |

- 28BYJ-48 through 3:1: 29.4 deg/s with no load (datasheet 1000 Hz half-steps), 17.7 deg/s if it starts without a ramp. With 500 g at 45 cm and a 1.5x margin, the fastest 90 deg turn is about 10.8 s (peak 11.0 deg/s, 4.2 deg/s^2). The firmware limits are set to 10 deg/s and 4 deg/s^2 in config.yaml.
- Motor rpm at 60 deg/s: base 30, shoulder 300, elbow 300 (base = 28BYJ-48 output shaft). Step rate at 60 deg/s: base 2038 Hz, shoulder 16000 Hz, elbow 16000 Hz.
- Output resolution: base 0.0294 deg, shoulder 0.0037 deg, elbow 0.0037 deg.

## F. Elbow belt and gearbox position

Worst elbow torque needed with 500 g (moving): 1.86 N*m; most the elbow can push: 5.33 N*m. 6 mm GT2 limits: Gates working tension 26 N, break 1030 N.

| Pulleys (both ends) | Gearbox at shoulder: tension needed / if jammed | Gearbox at elbow: tension needed / if jammed |
|---|---|---|
| 20T (r = 6.4 mm) | 293 N / 838 N | 13 N / 39 N |
| 36T (r = 11.5 mm) | 163 N / 465 N | 7 N / 22 N |
| 60T (r = 19.1 mm) | 98 N / 279 N | 4 N / 13 N |
| 80T (r = 25.5 mm) | 73 N / 209 N | 3 N / 10 N |

Moving payload after one change (kg; shoulder, elbow and wrist at 1.5x; the base-included figure in brackets):

| Change | 30 cm out, gripper down at the table | 45 cm out, gripper down at the table | 30 cm out, gripper level at shoulder height | 45 cm out, gripper level at shoulder height | Full reach, everything horizontal |
|---|---|---|---|---|---|
| as configured (28BYJ base, gearbox at elbow) | 0.39 (0.00) | 0.09 (0.00) | 0.50 (0.00) | 0.20 (0.00) | 0.00 (0.00) |
| NEMA 17 base | 0.39 (0.39) | 0.09 (0.09) | 0.50 (0.50) | 0.20 (0.20) | 0.00 (0.00) |
| gearbox at the shoulder (lighter elbow, but the belt fails) | 0.52 (0.00) | 0.19 (0.00) | 0.50 (0.00) | 0.29 (0.00) | 0.05 (0.00) |
| A4988 at 1.0 A (no heatsink) | 0.05 (0.00) | 0.00 (0.00) | 0.19 (0.00) | 0.00 (0.00) | 0.00 (0.00) |
| A4988 at 1.7 A (motor rating; heatsink + fan) | 0.53 (0.00) | 0.17 (0.00) | 0.50 (0.00) | 0.29 (0.00) | 0.03 (0.00) |
| cycloidal efficiency 0.85 instead of 0.75 | 0.53 (0.00) | 0.17 (0.00) | 0.50 (0.00) | 0.29 (0.00) | 0.03 (0.00) |
| shoulder spring cancelling 80% of the arm's own weight | 0.85 (0.00) | 0.49 (0.00) | 0.50 (0.00) | 0.50 (0.00) | 0.29 (0.00) |
| acceleration 90 deg/s^2 | 0.45 (0.00) | 0.13 (0.00) | 0.51 (0.00) | 0.24 (0.00) | 0.00 (0.00) |
| lighter links (1.6 mm walls) | 0.42 (0.00) | 0.11 (0.00) | 0.50 (0.00) | 0.22 (0.00) | 0.00 (0.00) |
| 36:1 instead of 30:1 | 0.59 (0.00) | 0.22 (0.00) | 0.50 (0.00) | 0.33 (0.00) | 0.05 (0.00) |
| spring 80% + A4988 1.7 A + 90 deg/s^2 | 1.07 (0.00) | 0.66 (0.00) | 0.51 (0.00) | 0.51 (0.00) | 0.41 (0.00) |

## G. Handwriting (7 mm letters, HELLO at 30 cm)

Backlash used (deg at the output): base 0.80, shoulder 0.30, elbow 0.30, wrist_pitch 0.50. Wrist servo deadband 5 us = 0.45 deg with direct drive.

| Setup | Error p95 | Floor with zero backlash |
|---|---|---|
| Arm writes, as designed (28BYJ base) (base 0.80 deg) | 2.97 mm | 0.61 mm |
| Arm writes, base closed-loop on its AS5600 (base 0.19 deg) | 0.90 mm | 0.61 mm |
| Arm writes, NEMA 17 base (3:1 gears) (base 0.30 deg) | 1.26 mm | 0.63 mm |
| Arm writes, NEMA 17 base + AS5600 loop (base 0.19 deg) | 0.91 mm | 0.63 mm |
| 5-bar pen tool writes (2x SG90, 1.9 deg play each), arm still | 0.71 mm + 2.53 mm arm wander (NEMA base: + 1.22 mm; NEMA base with a 0.12 N*m friction pad: + 0.44 mm) | |

One joint group at a time (others zero), as designed: base (28BYJ-48 + spur gears) 2.95 mm, shoulder + elbow cycloidals 0.61 mm, wrist pitch (MG996R play) 0.70 mm. **base (28BYJ-48 + spur gears) limits accuracy most.**

Even with zero backlash everywhere the error is 0.61 mm: that floor is the MG996R's 5 us deadband (0.45 deg at the wrist with direct drive, x 100 mm of pen), so no amount of backlash work alone gets 7 mm letters under 0.5 mm.

As designed, by letter size: 7 mm letters 2.97 mm, 10 mm letters 3.01 mm, 30 mm letters 3.09 mm.

Share of the writing where paper drag pushes each joint across its backlash: base 68%, shoulder 0%, elbow 0%, wrist_pitch 63%.

## H. Power budget

| Load | Rail | Holding (A) | Moving (A) | Worst / stall (A) |
|---|---|---|---|---|
| shoulder 17HS4401S + A4988 | 12 V | 0.42 | 0.99 | 0.99 |
| elbow 17HS4401S + A4988 | 12 V | 0.42 | 0.99 | 0.99 |
| base 28BYJ-48 + ULN2003 | 5 V | 0.16 | 0.16 | 0.16 |
| wrist pitch MG996R | 6 V | 0.31 | 0.90 | 2.50 |
| wrist roll MG90S | 6 V | 0.01 | 0.25 | 0.70 |
| pen tool 2x SG90 (worst tool fitted) | 6 V | 0.02 | 0.40 | 1.30 |
| logic: Blue Pill, 4x AS5600, TCA9548A, OLED | 5 V | 0.12 | 0.12 | 0.12 |

| Total | Holding | Moving | Worst (everything stalled at once) |
|---|---|---|---|
| From the 12 V 5 A adapter | 1.16 A | 2.98 A | 4.62 A (1.08x) |
| 6 V servo XL4016 (5 A continuous) | 0.34 A | 1.55 A | 4.50 A (1.11x) |
| 5 V base XL4016 | 0.16 A | 0.16 A | 0.16 A |
| NEMA 17 base option, from the adapter | 1.51 A | 3.38 A | 5.02 A |

An A4988 draws far less from 12 V than its phase current, because its chopper works like a buck converter: about I^2 x (coil + MOSFET resistance) / 12 V, plus the mechanical power.

## I. Blue Pill pin map

| Pin | Connects to | Notes |
|---|---|---|
| PA0 | wrist pitch servo PWM | TIM2_CH1, 50 Hz |
| PA1 | wrist roll servo PWM | TIM2_CH2 |
| PA2 | gripper SG90 / pen servo A PWM | TIM2_CH3 (USART2 not used) |
| PA3 | pen servo B PWM | TIM2_CH4 |
| PA4 | base limit switch | input, pull-up, switch to GND |
| PA5 | shoulder limit switch | input, pull-up |
| PA6 | elbow limit switch | input, pull-up |
| PA7 | e-stop sense (NC contact 2) | input, pull-up, EXTI: high = pressed |
| PA8 | elbow STEP | GPIO, timer-ISR step pulses |
| PA9 | USART1 TX -> laptop (USB-TTL RX) | 115200 |
| PA10 | USART1 RX <- laptop (USB-TTL TX) | 5 V tolerant |
| PA11 | USB D- | leave free (USB CDC later) |
| PA12 | USB D+ | leave free |
| PA13 | SWDIO | ST-Link, keep free |
| PA14 | SWCLK | ST-Link, keep free |
| PB0 | ULN2003 IN1 | GPIO |
| PB1 | ULN2003 IN2 | GPIO |
| PB5 | elbow DIR | GPIO |
| PB6 | I2C1 SCL -> TCA9548A + OLED | 4.7 k pull-up to 3.3 V |
| PB7 | I2C1 SDA -> TCA9548A + OLED | 4.7 k pull-up to 3.3 V |
| PB10 | ULN2003 IN3 | GPIO (I2C2/USART3 not used) |
| PB11 | ULN2003 IN4 | GPIO |
| PB12 | shoulder EN | GPIO, high = driver off (A4988 EN is active low) |
| PB13 | shoulder STEP | GPIO |
| PB14 | shoulder DIR | GPIO |
| PB15 | elbow EN | GPIO |
| PC13 | on-board LED | status |

27 pins used, duplicates: none. Spare: PB8, PB9, PB3*, PB4*, PA15*, PC14, PC15 (* needs JTAG disabled with SWD kept). A4988 MS1-MS3 tied high in hardware for 1/16, RESET tied to SLEEP, A4988 logic at 3.3 V.

## J. Links, sleeve joints and printing

- Link mass (PETG box 40 x 30 mm, 2.4 mm walls, 20% infill): upper arm 260 g, forearm 229 g.
- upper arm split, 1 kg, arm straight out: moment 6.94 N*m; sleeve bending stress 2.8 MPa (10.8x); if the sleeve is loose, one insert takes 278 N (insert pull-out 1.44x, M3 hole bearing 0.65x).
- forearm split, 1 kg, arm straight out: moment 2.72 N*m; sleeve bending stress 1.1 MPa (27.5x); if the sleeve is loose, one insert takes 109 N (insert pull-out 3.68x, M3 hole bearing 1.65x).
- upper arm split, 500 g, arm straight out: moment 4.42 N*m; sleeve bending stress 1.8 MPa (16.9x); if the sleeve is loose, one insert takes 177 N (insert pull-out 2.26x, M3 hole bearing 1.02x).
- forearm split, 500 g, arm straight out: moment 1.54 N*m; sleeve bending stress 0.6 MPa (48.4x); if the sleeve is loose, one insert takes 62 N (insert pull-out 6.48x, M3 hole bearing 2.92x).
- Tip sag at full reach: 6.0 mm with 1 kg, 3.8 mm with 500 g.

| Part | Size (mm) | Fits the M200 (200 x 200 x 180)? |
|---|---|---|
| upper_arm_half_long (150 mm + 45 mm sleeve) | 195 x 40 x 30 | yes, flat |
| upper_arm_half_short | 150 x 40 x 30 | yes, flat |
| forearm_half_long (125 mm + 45 mm sleeve) | 170 x 40 x 30 | yes, flat |
| forearm_half_short | 125 x 40 x 30 | yes, flat |
| cycloidal_housing (x2) | 90 x 90 x 45 | yes, flat |
| base_gear_45T_m1.5 (3:1 with a 15T pinion) | 71 x 71 x 10 | yes, flat |
| base_housing (covers the 152 mm lazy Susan) | 180 x 180 x 70 | yes, flat |
| base_top_plate | 170 x 170 x 6 | yes, flat |
| shoulder_bracket | 120 x 80 x 110 | yes, flat |
| gripper_jaws | 130 x 60 x 25 | yes, flat |
| pen_five_bar | 80 x 60 x 30 | yes, flat |
| elbow_pulley_20T | 16 x 16 x 10 | yes, flat |

## K. Tool changer (planned for later; same magnets as before)

- Docked tool tips above the table with the rack at 70 mm: gripper 0 mm, pen 15 mm
- Magnets sideways with 500 g: margin 0.39; pull needed 35.1 N (you have 15 N).
- One swap: 51.9 s at the configured speeds (the 28BYJ-48 base can't make its part of it that fast).
