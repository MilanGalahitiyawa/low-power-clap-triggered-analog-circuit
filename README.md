# low-power-clap-triggered-analog-circuit
Fully analog, low-power double-clap detection circuit optimized for minimal component count. Employs a 555-timer-based edge-triggering technique to suppress multiple triggers from a single clap and ensure reliable two-clap activation, targeted for battery-powered key-tag devices. Verified using LTspice simulation.

This repository contains the design and LTspice simulation of a fully analog, low-power clap-triggered circuit intended for key-tag applications. The design focuses on minimal component count and low power consumption.

## Design Objective
- Detect **two consecutive claps** (double-clap)
- Avoid multiple triggers from a single clap
- Operate with **low power consumption**
- Use **minimal discrete components**
- No microcontroller or digital logic

## Design Approach
- An analog microphone front-end detects sound impulses
- A **555 timer configured as an edge-triggered monostable** is used to:
  - Convert a clap event into a short pulse
  - Prevent both timing stages from triggering due to a single clap
- Sequential pulse logic ensures beeping occurs **only after two claps**
- The output drives a simple audible alert (buzzer)

## Key Features
- Fully analog implementation
- Edge-triggering to suppress false multiple triggers
- Designed and verified using **LTspice**
- Suitable for compact, battery-powered key-tag devices

## Files
- `.asc` LTspice schematic
- Simulation waveforms
- Design notes (calculations/explanations)

## Tools Used
- LTspice

## Author
Milan Galahitiyawa
