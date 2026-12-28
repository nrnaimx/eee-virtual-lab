# EEE Virtual Lab — 3D Breadboard & Circuit Simulator

> **EEE Virtual Lab** — a free, zero-install browser simulator (3D breadboard + schematic editor + live 2-channel oscilloscope) with **27 guided labs**, **47 presets**, **100+ components**, a truth-table / K-Map solver, and JSON/PNG export & share links.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-elab.nrnaim.com-2ea44f?style=for-the-badge)](https://elab.nrnaim.com/) [![Project Page](https://img.shields.io/badge/Project%20Page-nrnaim.com-blue?style=for-the-badge)](https://www.nrnaim.com/projects/eee-virtual-lab-simulator) [![Blog](https://img.shields.io/badge/Blog-Read%20the%20Story-orange?style=for-the-badge)](https://www.nrnaim.com/blog/eee-virtual-lab-elab-nrnaim)

![EEE Virtual Lab — 3D Breadboard & Circuit Simulator](https://www.nrnaim.com/images/blog/eee-virtual-lab.webp)

| | |
|---|---|
| **Category** | Hardware & EEE — Featured / Case Study |
| **Client** | DIU EEE Students & Self-Directed |
| **Role** | Creator & Full-Stack Developer — Naim Rahman |
| **Platform** | Web App — desktop & mobile browser, zero install, no signup, free |
| **Live** | https://elab.nrnaim.com/ |
| **Project page** | https://www.nrnaim.com/projects/eee-virtual-lab-simulator |
| **Blog** | https://www.nrnaim.com/blog/eee-virtual-lab-elab-nrnaim |

## About

**EEE Virtual Lab** is a browser-based **3D Virtual Breadboard and Circuit Schematic Simulator**. Practice circuits, logic gates, and lab experiments anytime — without physical hardware.

Built for Electrical & Electronic Engineering (EEE) students, it brings the electronics lab to your browser: **zero install**, **no signup**, **free**, and **mobile friendly**, so you can learn, test, and revise wherever you are.

## At a Glance

- 🧪 **27 guided labs** — Combinational (7), Sequential (5), Analog (4), Projects (11)
- 🎛️ **47 ready-made presets** across digital, analog, and microcontroller categories
- 🧩 **100+ components** — 7400-series ICs, passives, semiconductors, sensors, outputs, and MCU modules
- 📊 **Truth-table + K-Map solver** built into the board
- 💾 **Export / import JSON, share links, and PNG screenshots**

## Features

### 3D Virtual Breadboard & Schematic Editor

- Interactive wiring on a 3D virtual trainer / breadboard (60-column board with power rails)
- Switch to a clean schematic editor (Proteus / Logisim style) with logic, analog, digital I/O, power, and display parts
- Input switches (S0–S7), push buttons, clock pulse, output LEDs (L0–L7), hex/decimal readouts

### Built-in Instruments

- **Regulated DC power supply** — +5V / +3.3V / 10V / 12V rails (plus negative rail)
- **2-channel live oscilloscope** — watch waveforms in real time
- **Function generator** — sine / square / triangle
- **Logic probe** — HIGH / LOW / FLOAT detection
- **7-segment display** (auto CA/CC)
- **Piezo buzzer**

### Truth Table + K-Map Solver

- Auto-detect wired switches & LEDs, or pick inputs/outputs manually
- Generate the full truth table, click any row to apply it live on the board, or replay every row
- Boolean analysis with minterms Σm / maxterms ΠM and simplified SOP expression
- 2-variable and 3-variable Karnaugh maps (Gray code)
- Copy the table or download it as CSV

### Tools & Workflow

- Export / import circuits as **JSON**
- **Share link** — copy a shareable circuit URL
- **PNG screenshot** export of the board / schematic
- Auto-save, undo/redo, zoom & fit-to-screen
- High-contrast mode, fullscreen, light/dark UI themes, sound effects toggle

## Guided Labs (27)

Combinational (7) · Sequential (5) · Analog (4) · Projects (11)

### Experiments

| ID | Title |
|---|---|
| EXP 01 | Logic Gates & Boolean Algebra |
| EXP 02 | Half Adder & Full Adder Circuits |
| EXP 03 | Multiplexer & Demultiplexer |
| EXP 04 | Encoder & Decoder Circuits |
| EXP 05 | SR / JK / D / T Flip-Flops |
| EXP 06 | Shift Registers & Counters |
| EXP 07 | BCD to 7-Segment Decoder |
| EXP 08 | 555 Timer (Astable / Monostable) |
| EXP 09 | Voltage Divider & Ohm's Law |
| EXP 10 | Diode & LED Circuits |
| EXP 11 | BJT Transistor Switch (BC547) |
| EXP 12 | MOSFET & LDR Light Sensor |
| EXP 13 | RC Filter & Capacitor Charging |
| EXP 14 | Comparator & Op-Amp (LM358) |
| EXP 15 | K-Map & Boolean Simplification |

### Projects

| ID | Title |
|---|---|
| PROJ 01 | Traffic Light Controller |
| PROJ 02 | Digital Clock Counter (00–99) |
| PROJ 03 | Water Level Indicator |
| PROJ 04 | Automatic Night Lamp (LDR) |
| PROJ 05 | Electronic Dice (Random) |
| PROJ 06 | Door Bell & Alarm System |
| PROJ 07 | PWM Motor Speed Controller |
| PROJ 08 | Binary Calculator (4-Bit) |
| PROJ 09 | Security Keypad Lock |
| PROJ 10 | Temperature Alarm (NTC) |
| PROJ 11 | Quiz Buzzer (First Press) |
| PROJ 12 | Parking Counter System |

## Presets (47)

Ready-to-load schematic presets, grouped by category:

- **Basic & Gates (7)** — LED + resistor, logic gates, switch + LED, voltage divider, pull-up/down, RC low-pass, buzzer + button
- **Combinational (8)** — half/full adder, 4-bit adder, 2:1 / 4:1 mux, 1:4 demux, 2:4 decoder, BCD to 7-segment
- **Sequential (7)** — SR/JK/D/T flip-flops, 4-bit counter, shift register, decade counter
- **Analog & Timer (7)** — 555 astable/monostable, PWM dimmer, LM358 comparator, voltage follower, RC oscillator, transistor switch
- **Sensors & Output (6)** — LDR night lamp, NTC alarm, potentiometer ADC, RGB mixer, relay driver, servo sweep
- **Microcontroller (6)** — Arduino blink, ESP32 Wi-Fi LED, Pi GPIO LED, Pico blink, Arduino + LCD, ESP32 + sensor
- **Advanced (6)** — ALU 4-bit, traffic light, digital clock, water level, electronic dice, keypad lock

## Component Library (100+)

- **7400-series & linear ICs** — logic gates (7400/7402/7404/7408/7432/7486…), adders (7483), mux/demux (74151/74138/74139), flip-flops & counters (7474/7476/7490/7493/74163/74194…), BCD decoder (7447), plus **555 timer**, **LM358 op-amp**, and **7805 regulator**
- **Passives** — resistors, potentiometers, capacitors (ceramic/electrolytic), inductors, crystals, fuses
- **Semiconductors** — LEDs (multiple colors, RGB), diodes, Zener, BC547 NPN / PNP transistors, MOSFETs
- **Inputs & sensors** — switches, push buttons, LDR, NTC thermistor, IR / PIR / ultrasonic sensors
- **Outputs** — 7-segment displays, LCD, buzzer, relay, DC/servo/stepper motors, LED bar graph
- **Microcontroller modules** — Arduino Uno, ESP32, Raspberry Pi, Raspberry Pi Pico

### Schematic Parts (summary)

The schematic editor mirrors the board library with clean symbols: logic gates, combinational and sequential blocks, analog parts (555, LM358, 7805), digital I/O, power sources, and displays — so a circuit can be drawn as a diagram or wired on the breadboard.

## How to Use

1. Open **https://elab.nrnaim.com/** — no install or signup needed.
2. Choose **3D Board** for breadboard wiring or **Schematic** for diagram drawing.
3. Load a **guided lab** or a **preset**, or start from a blank board.
4. Drag components from the Parts panel and wire them up.
5. Power the circuit and toggle switches / clock to run it live.
6. Probe signals with the logic probe, 7-segment display, and 2-CH oscilloscope; verify logic with the truth-table / K-Map tool.
7. Export JSON, copy a share link, or save a PNG screenshot of your work.

## Who It's For

EEE students — especially DIU EEE students working through Digital Logic Design (DLD) and EEE lab courses — who want to practice experiments, verify truth tables, and build mini-projects anytime, without needing physical hardware.

## Tech

Circuit Simulation · 3D Breadboard · Schematic Editor · Oscilloscope · Digital Electronics · JavaScript · HTML5 Canvas · WebGL / Three.js-style 3D · Custom JS circuit engine · No build step

## Links

- 🚀 **Live app:** https://elab.nrnaim.com/
- 📄 **Project page:** https://www.nrnaim.com/projects/eee-virtual-lab-simulator
- ✍️ **Blog:** https://www.nrnaim.com/blog/eee-virtual-lab-elab-nrnaim

---

Made by [Naim Rahman](https://www.nrnaim.com) · [GitHub @nrnaimx](https://github.com/nrnaimx)
