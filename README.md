# analog-gesture-detection-system
## Project Overview

A hardware-based gesture detection system that converts finger bending into three discrete communication states: **READY, YES and HELP**.

The system uses a single flex sensor, analog signal conditioning, comparator-based voltage thresholding and digital logic. An Arduino Uno interfaces with an LCD to display the detected gesture.

## Objectives

- Design a single-sensor gesture detection system.
- Implement analog signal conditioning using operational amplifiers.
- Classify gestures using hardware-based voltage thresholding.
- Minimize dependence on software-based signal processing.
- Validate the design through circuit simulation and hardware implementation.

## System Architecture

```mermaid
flowchart TD
    A[Flex Sensor] --> B[Voltage Divider]
    B --> C[LM324 Signal Conditioning]
    C --> D[LM393 Dual Comparator]
    D --> E[Digital Logic / Arduino Uno]
    E --> F[Output Display]
    F --> G[READY]
    F --> H[YES]
    F --> I[HELP]
```

## Components Used

| Component | Function |
|---|---|
| Flex Sensor | Detects finger bending |
| LM324N | Analog signal buffering and conditioning |
| LM393NG | Voltage threshold detection |
| 74HC04 | NOT logic gate |
| 74HC08 | AND logic gate |
| 74HC02 | NOR logic gate |
| Arduino Uno | Digital flag processing and LCD interfacing |
| 16x2 I2C LCD | Displays detected gesture |
| Resistors and Capacitors | Reference voltages and signal conditioning |
| LEDs | Simulation output indicators |

## Working Principle

1. The flex sensor changes its resistance according to the degree of finger bending.
2. A voltage divider converts the resistance variation into an analog voltage.
3. The LM324 signal-conditioning stage buffers and filters the analog signal.
4. The LM393 dual comparator compares the conditioned voltage against reference voltages of 2 V and 3 V.
5. Digital logic classifies the input into one of three gesture states.
6. The hardware prototype uses an Arduino Uno and LCD to display the corresponding message.

## Gesture Classification

| Conditioned Input Voltage | Output State |
|---|---|
| Vin > 3 V | READY |
| 2 V < Vin < 3 V | YES |
| Vin < 2 V | HELP |

## Multisim Simulation

The analog circuit and digital classification logic were designed and simulated using NI Multisim 14.

### Simulation Result 1

![Simulation Result 1](images/result%201.png)

### Simulation Result 2

![Simulation Result 2](images/result%202.png)

### Simulation Result 3

![Simulation Result 3](images/result%203.png)

## Hardware Implementation

The hardware prototype integrates the flex sensor, analog processing circuit, Arduino Uno and a 16x2 I2C LCD.

### READY State

![READY State](outputs/output1.jpg)

### YES State

![YES State](outputs/output2.png)

### HELP State

![HELP State](outputs/output3.png)

Note: Prototype photographs may contain privacy-related image edits to remove personal identification details.

## Tools and Technologies

- NI Multisim 14
- Arduino Uno
- Analog Circuit Design
- Operational Amplifiers
- Comparator Circuits
- Digital Logic Design
- Sensor Interfacing
- Embedded Systems

## Repository Structure

```text
analog-gesture-detection-system/
├── Multisim/     # Editable circuit design
├── docs/        # Detailed project report
├── images/      # Simulation results
├── outputs/     # Hardware prototype results
└── README.md    # Project documentation
```

## How to Run the Simulation

1. Download the Multisim circuit file.
2. Open the file using NI Multisim 14.
3. Start the circuit simulation.
4. Vary the input potentiometer to emulate flex sensor resistance variations.
5. Observe the LED outputs corresponding to the different voltage ranges.

[Download Multisim Circuit](Multisim/analog%20gesture%20detection%20system.ms14)

## Key Engineering Features

- Hardware-based analog signal classification.
- Two-threshold comparator architecture.
- Analog and digital circuit integration.
- Single-sensor gesture recognition.
- Simulation and hardware prototyping.

## Potential Applications

- Assistive communication systems.
- Human-machine interfaces.
- Wearable gesture-based controllers.
- Non-verbal signalling systems.

## Future Improvements

- Comparator hysteresis to reduce threshold instability.
- Improved flex sensor calibration.
- Multi-sensor gesture recognition.
- Compact PCB implementation.
- Quantitative power consumption and response time analysis.
- Documentation and inclusion of Arduino firmware.

## Project Documentation

[View Detailed Project Report](docs/analog-gesture-detection-system.pdf)

## Author

**Shyam Sundar A**

B.Tech Electronics and Communication Engineering  
Vellore Institute of Technology (VIT)
