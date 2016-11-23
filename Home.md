# The Jitter-Meter

## Motivation

This project was initiated to assess the frequency accuracy of a test bench:
- A CPU is updating a simulation model of a plant.
- IO boards are transmitting the state vector of the plant to various control computers under tests.

The CPU is running an OS that is not of an hard real time type. This OS globally does the job anyway, except during short and exceptional situations where some cycles (or OS ticks) may be delayed, or even lost.
The purpose was therefore to deploy a tool able to monitor the jitter affecting the OS ticks.
When a real time issue is detected in the test results, the monitoring tool is first checked to decide whether the root cause is the test bench jitter or in the design of the system under tests.

## General principles of the JitterMeter

<p align="center">
<img src=https://raw.githubusercontent.com/Art-ut-Kia/JitterMeter/master/WikiIllustrations/JitterMeterWiring.png width=500>
</p>