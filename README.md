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

## 💻 LTspice Simulation

The function generator circuit was designed and simulated using **LTspice** to analyse its transient response and verify the generation of different waveforms.

Transient analysis was performed to examine the circuit behaviour and observe the square, triangular, and sine-like outputs.

### Simulation Results

#### 1. Square Wave Output

The oscillator stage produces a periodic square-like waveform through alternate switching of the BC547B transistors.

![Square Wave Simulation](Images/Squarewave.png)

*Figure 4: Simulated square wave output.*

#### 2. Triangular Wave Output

The RC waveform-processing network transforms the oscillator signal into a triangular-like waveform.

![Triangle Wave Simulation](Images/Triangularwave.png)

*Figure 5: Simulated triangular wave output.*

#### 3. Sine Wave Output

A transistor-based nonlinear shaping stage modifies the input waveform to produce an approximately sinusoidal output.

![Sine Wave Simulation](Images/Sinewave.png)

*Figure 6: Simulated sine-like waveform output.*

### Simulation Tool

- **Software:** LTspice
- **Analysis:** Transient Analysis
- **Simulation Model:** BC547B NPN transistors
- **Supply Voltage:** 9V DC
## 🔧 Hardware Implementation

After completing the circuit design and LTspice simulation, the function generator was physically assembled and tested on a breadboard.

The circuit was implemented using BC547B NPN transistors, resistors, capacitors, switches, and other passive components. A 9V DC supply was used to power the circuit.

The capacitor-selection switches allow different timing capacitances to be selected, changing the operating frequency of the oscillator.

The assembled hardware was tested to observe the generation of square, triangular-like, and sine-like waveforms.

### Hardware Setup

- **Implementation:** Breadboard
- **Transistors:** BC547B NPN
- **Power Supply:** 9V DC
- **Frequency Selection:** Capacitor switching network
- **Bias Adjustment:** 100 kΩ potentiometer

## 📊 Experimental Results

The physically implemented function generator was tested using four different timing capacitor pairs. The measured output frequency changed according to the selected capacitance.

| Timing Capacitor | Measured Frequency |
|:---:|:---:|
| 1 µF | 14 Hz |
| 100 nF | 139 Hz |
| 10 nF | 1.026 kHz |
| 1 nF | 6.99 kHz |

### Observations

- The output frequency increased as the timing capacitance decreased.
- The capacitor-selection network provided four distinct operating frequency ranges.
- The circuit demonstrated the generation of square, triangular-like, and sine-like waveforms.
- The measured values demonstrate the relationship between the RC timing network and oscillator frequency.

*Note: These values are experimental measurements from the hardware implementation and may vary with component tolerances and circuit conditions.*

## 🚀 Applications

A transistor-based function generator can be used in several basic electronics applications:

- **Circuit Testing:** Provides test waveforms for evaluating and troubleshooting electronic circuits.
- **Analog Circuit Experiments:** Useful for studying the behaviour of RC networks, transistor amplifiers, and waveform-shaping circuits.
- **Educational Demonstrations:** Demonstrates oscillator operation and waveform generation using discrete electronic components.
- **Signal Processing Experiments:** Can serve as a basic signal source for experimenting with filters and other analog circuits.
- **Electronics Laboratory Projects:** Provides a low-cost platform for understanding practical waveform generation.

## ⚠️ Limitations

- The output frequency is available in four selectable ranges rather than through continuous calibrated adjustment.
- The output waveform quality may vary with transistor characteristics and component tolerances.
- The sine-like output may contain some distortion due to the nonlinear transistor shaping process.
- Output amplitude and frequency stability have not been fully characterised.

## 🔮 Future Improvements

- Introduce a wider and more continuous frequency adjustment range.
- Improve sine-wave shaping to reduce harmonic distortion.
- Add output amplitude control.
- Improve frequency stability and calibration.
- Design a dedicated PCB instead of using a breadboard.
- Characterise the output waveforms using an oscilloscope and suitable measurement instruments.

  ## 🧩 Components Used

The following components were used to construct the function generator:

| Component            | Specification / Value |
| NPN Transistors      | BC547B |
| Resistors            | Various resistance values |
| Potentiometer        | 100 kΩ |
| Timing Capacitors    | 1 µF, 100 nF, 10 nF, 1 nF |
| Power Supply         | 9V DC |
| Switches             | SPDT / DPDT switches |
| Prototyping Board    | Breadboard |
| Connecting Wires     | Jumper wires |

## 💻 Tools & Software

The following tools were used during the design, simulation, and documentation of this project:

- **LTspice:** Circuit design and transient simulation.
- **Breadboard:** Physical circuit implementation and testing.
- **Oscilloscope:** Observation and measurement of output waveforms.
- **GitHub:** Project documentation, source files, and image hosting.


