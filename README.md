# 12V to 220V DC-AC Inverter
This project is an educational inverter using discrete low-cost components such as 555 timers, comparators, BJTs, diodes and capacitors. It features an H-bridge to alternate current in the transformer. It works upon the principle of Sinusoidal Pulse Width Modulation (SPWM) where a high frequency carrier wave (usually a sawtooth) is modulated by a reference lower frequency sine wave.
## Features
* Input-Output voltage: 12V DC to 220V AC
* Max Output Power: 10-12 W (Depend on transformer used, can reach 30 W)
* Dead time to prevent shoot through

## How an Inverter works
An inverter works by controlling the direction of current in an inductive load, typically motors and transformers, to mimic the changing flux in the load in order to drive it. This is achieved using switches arranged in an H-bridge configuration. A controller then drives the H-bridge to alternate the current in the load.
