# Firmware

STM32CubeIDE project for the STM32F103C8T6 Blue Pill (C). First motion tests run on an Arduino Uno.

Planned modules:
- Stepper control for the shoulder and elbow (A4988: STEP/DIR/EN)
- Base stepper control (28BYJ-48 through ULN2003)
- Homing with limit switches, position feedback from 4× AS5600 encoders through a TCA9548A mux
- Servo PWM for the wrist and tools
- Serial command interface to the laptop
- Inverse kinematics
- Tool changer sequence
