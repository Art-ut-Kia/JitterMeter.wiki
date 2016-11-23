# The Jitter-Meter

## Motivation

This project was initiated to assess the frequency accuracy of a test bench:
- A CPU is updating a simulation model of a plant.
- IO boards are transmitting the state vector of the plant to various control computers under tests.

The CPU is running an OS that is not of an hard real time type. This OS globally does the job anyway, except during short and exceptional situations where some cycles (or OS ticks) may be delayed, or even lost.
The purpose was therefore to deploy a tool able to monitor the jitter affecting the OS ticks.
When a real time issue is detected in the test results, the monitoring tool is first checked to decide whether the root cause is the test bench jitter or in the design of the system under tests.

## General principles of the JitterMeter

The following picture depicts the time organisation of the simulation:
<p align="center">
<img src=https://raw.githubusercontent.com/Art-ut-Kia/JitterMeter/master/WikiIllustrations/OsTicks.png>
</p>
On each OS tick, the bench CPU starts to update the plant model. When the model is ready, the results (i.e. the plant state vector componants) are transmitted by the IO boards.

The goal of the Jitter-Meter is to assess the fluctuations affecting the OS ticks period (aka jitter).
In this purpose, the bench software is instrumented by adding the transmission of an RS232 NULL character at the very begining of each cycle.
The NULL character is made of:
- 1 start bit at zero; and
- 8 bits at zero also
- 1 stop bit at one
The RS232 line then turns back to its space state.
This globally results in a 9-bit pulse width:

<p align="center">
<img src=https://raw.githubusercontent.com/Art-ut-Kia/JitterMeter/master/WikiIllustrations/Rs232pulses.png>
</p>

<p align="center">
<img src=https://raw.githubusercontent.com/Art-ut-Kia/JitterMeter/master/WikiIllustrations/JitterMeterWiring.png width=500>
</p>