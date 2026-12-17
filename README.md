# Radio Transmitter and Receiver Project

This repository contains KiCad hardware designs for a simple radio communication system. The transmitter is currently designed and laid out in KiCad; the receiver directory is reserved for future work.

## Project status

| Section | Status |
| --- | --- |
| Transmitter schematic | Designed |
| Transmitter PCB layout | Designed |
| Transmitter fabrication and testing | Not completed |
| Receiver schematic | Not started |
| Receiver PCB layout | Not started |

## Transmitter

The transmitter project is located in [transmitter/](transmitter/). It uses:

- a 3.3 V supply
- a 2N3904 NPN transistor
- a condenser microphone input
- an inductive tuned circuit
- 30 pF variable tuning
- fixed capacitors and resistors
- a PCB antenna/test point

The design files are:

- [transmitter/transmitter.kicad_sch](transmitter/transmitter.kicad_sch) - schematic
- [transmitter/transmitter.kicad_pcb](transmitter/transmitter.kicad_pcb) - PCB layout
- [transmitter/transmitter.kicad_pro](transmitter/transmitter.kicad_pro) - KiCad project
- [transmitter/report.txt](transmitter/report.txt) - footprint and project report

## Components

| Reference | Part | Value |
| --- | --- | --- |
| BT1 | Supply/header | 3.3 V |
| Q1 | NPN transistor | 2N3904 |
| MK1 | Condenser microphone | Microphone |
| R1 | Resistor | 47 kOhm |
| R2 | Resistor | 330 Ohm |
| C1 | Capacitor | 1 nF |
| C2 | Capacitor | 10 pF |
| C3 | Capacitor | 1 uF |
| VC1 | Variable capacitor | 30 pF |
| L1 | Inductor | 100 nH, 4 turns over 6 mm |
| AE1 | Antenna | PCB/test-point connection |

Component values may require measurement and tuning for the intended application. The effective operating frequency has not yet been characterized.

## Current PCB and schematic

### Schematic

![Transmitter schematic](images/transmitter/Screenshot%202026-12-17%20154905.png)

The schematic contains the microphone input, 2N3904 RF/amplifier stage, tuned inductor and capacitor network, supply connection, and antenna connection.

### PCB layout

![Transmitter PCB layout](images/transmitter/Screenshot%202026-12-17%20154719.png)

The PCB is a two-layer through-hole layout. The layout is currently being reviewed for component placement, routing, and radio-frequency behavior.

### 3D board view

![Transmitter 3D view](images/transmitter/Screenshot%202026-12-17%20154808.png)

The 3D view shows the intended component arrangement and board appearance.

## Opening the project

1. Install KiCad 10 or a compatible recent KiCad release.
2. Open [transmitter/transmitter.kicad_pro](transmitter/transmitter.kicad_pro).
3. Review the schematic before opening the PCB.
4. Run Electrical Rules Check and Design Rules Check.
5. Inspect and verify all footprints and the antenna connection.
6. Generate fabrication files only after the design has been reviewed and tested.

## Receiver

The [receiver/](receiver/) directory is currently empty. The planned receiver will eventually contain its own KiCad project and PCB. It is not included in this repository yet.

## Safety and legal notice

This is a low-power radio experiment and must not be assumed to be legal or safe to operate in every location or frequency range.

- Unintended radio transmissions may interfere with licensed radio services.
- RF-emitting equipment may be subject to local licensing and technical limits.
- Do not connect this board to a commercial antenna or operate it near sensitive equipment until its frequency and output have been measured.
- Verify the circuit, supply polarity, component ratings, and PCB layout before applying power.

Use an appropriate RF test setup and comply with the regulations in your country.
