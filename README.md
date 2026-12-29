# DC Motor Speed Controller

An EE 316 Electronic Design Project (P3), documented in May 2024. The project explores DC motor speed control and a digital unit for displaying speed.

## System overview

The controller design described in the report uses optical sensing and signal conditioning, LM2917-8 frequency-to-voltage conversion, filtering, differential amplification, PWM, and an L298 motor driver.

Optical feedback is conditioned by a transimpedance stage and comparator. The frequency-to-voltage and filter stages provide a feedback signal for comparison; the PWM and motor driver form the actuation path.

## Counter and display

A 555 timer defines the counting interval. A falling-edge detector built with a D-type flip-flop, NOT gate and AND gate supplies the latch signal. CD4510 BCD up/down counters feed CD4543 latch/decoder/drivers, which drive a three-digit seven-segment display.

In the report's open-loop simulation, the timer's high interval is described as 750 ms, with an oscilloscope view of the timing signals.

## Documentation

[Counter and display report excerpt](dc-motor-counter-report.pdf) - pages 11-14 of the project report, with circuit figures, timing discussion and a component list.
