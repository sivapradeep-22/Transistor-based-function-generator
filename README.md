# Transistor-based-function-generator
A transistor-based function generator capable of generating square, triangular, and sine-like waveforms using discrete electronic components.

 ## Project Overview

This project focuses on the design and implementation of a discrete transistor-based function generator using BC547B NPN transistors and passive electronic components.

The circuit generates three types of waveforms: square, triangular, and sine-like. It uses a transistor-based oscillator, RC waveform-processing networks, and a nonlinear transistor stage to generate the respective outputs.

The system operates using a single 9V DC supply and provides four selectable frequency ranges through capacitor switching.

The circuit was designed and simulated using LTspice before being physically implemented and tested on a breadboard.

## 📷 Hardware Implementation

The function generator was physically constructed and tested on a breadboard using discrete electronic components.

![Function Generator Hardware](Picture1.jpg)

*Figure 1: Physical implementation of the transistor-based function generator.*

![Function Generator Hardware](Picture2.jpg)

*Figure 2: Alternate view of the assembled function generator, highlighting the component arrangement and breadboard connections.*

## ⚡ Key Features

- **Three Waveform Outputs:** Generates square, triangular, and sine-like waveforms.
- **Discrete Transistor Design:** Uses BC547B NPN transistors without dedicated function generator ICs or operational amplifiers.
- **Four Frequency Ranges:** Supports selectable frequency ranges using four capacitor pairs (1 µF, 100 nF, 10 nF, and 1 nF).
- **Adjustable Bias:** Incorporates a 100 kΩ potentiometer for bias adjustment.
- **Single Supply Operation:** Operates using a 9V DC power supply.
- **Simulation and Hardware:** Designed and simulated using LTspice and physically implemented on a breadboard.

## ⚙️ Circuit Architecture

The function generator consists of three primary stages:

### 1. Transistor-Based Oscillator
A transistor-based astable multivibrator using BC547B NPN transistors generates a periodic switching signal. The oscillation frequency is determined by the RC timing network.

### 2. RC Waveform Processing
An RC network processes the generated signal to produce a triangular-like waveform. The output characteristics depend on the resistance, capacitance, and operating frequency.

### 3. Transistor-Based Sine-Wave Shaping
A nonlinear transistor stage modifies the waveform to obtain a sine-like output. The shaping process utilises the nonlinear characteristics of BC547B transistors.

### Frequency Selection

Four selectable capacitor pairs are used to obtain different frequency ranges:

- 1 µF
- 100 nF
- 10 nF
- 1 nF

A 100 kΩ potentiometer provides bias adjustment to the oscillator stage.

## 🔌 Circuit Schematic

The complete circuit consists of a transistor-based oscillator and subsequent waveform-processing stages.

The schematic illustrates the interconnection of the BC547B transistors, RC timing networks, capacitor-selection switches, and waveform-shaping circuitry.

![Circuit Schematic](Schematic.png)

*Figure 3: Complete transistor-based function generator circuit schematic.*



