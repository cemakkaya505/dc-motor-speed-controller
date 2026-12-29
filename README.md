# DC Motor Speed Controller

An EE 316 Electronic Design Project (P3), documented in May 2024. The design explores closed-loop DC motor speed control using optical feedback, analog signal processing and PWM, alongside a digital counter and display.

## Project objectives

The system is designed to sense motor rotation, convert the speed-dependent signal into a voltage, compare it with an adjustable reference, and drive the motor accordingly. A separate timer, BCD counter and three-digit display section demonstrates how speed-related pulses can be counted and displayed.

## System architecture

The control loop combines optical sensing, analog signal conditioning and pulse-width modulation:

1. An optical sensor detects rotation. A transimpedance amplifier and comparator condition the sensor signal into pulses.
2. An LM2917-8 frequency-to-voltage converter produces a speed-dependent voltage, smoothed by an RC filter.
3. A differential amplifier compares the feedback voltage with an adjustable reference set by a potentiometer.
4. A PWM stage uses a Schmitt trigger, integrator and comparator to regulate the drive signal.
5. An L298 driver supplies the motor, closing the feedback loop.

## Counter and display

The digital section combines a 555 timer and falling-edge detector with 4510 BCD up/down counters, 4543 decoder/drivers and three 7-segment displays. The report includes timer, counter and display schematics and a component list.

## Design and simulation notes

The report gives expected frequency-to-voltage values of 390 mV at 166 Hz, 625 mV at 250 Hz and 925 mV at 400 Hz, with a 1 kOhm / 20 uF filter. These are design expectations, not measured hardware results.

The differential-amplifier and PWM plots in the report are simulation results. The project materials use LTspice and Proteus for circuit design and simulation.

## Documentation

[Counter and display report excerpt](dc-motor-counter-report.pdf) - four pages of schematics and component information from the project report.
