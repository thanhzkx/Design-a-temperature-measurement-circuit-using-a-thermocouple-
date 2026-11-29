
<h1 align="center">
  Thermocouple Temperature Measurement Circuit
</h1>

<p align="center">
  Design and Simulation of a Thermocouple-Based Temperature Measurement Circuit
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Altium_Designer-PCB_Design-A5915F?style=for-the-badge" alt="Altium">
  <img src="https://img.shields.io/badge/Multisim-Circuit_Simulation-007ACC?style=for-the-badge" alt="Multisim">
  <img src="https://img.shields.io/badge/Hardware-Analog_Electronics-2E8B57?style=for-the-badge" alt="Hardware">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=for-the-badge" alt="HCMUT">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#objectives">Objectives</a> ·
  <a href="#working-principle">Working Principle</a> ·
  <a href="#design-workflow">Design Workflow</a> ·
  <a href="#getting-started">Getting Started</a>
</p>

---

## Overview

This project focuses on the design and simulation of a temperature measurement circuit using a thermocouple sensor.

The project combines analog electronics, sensor interfacing, circuit simulation, schematic design, and printed circuit board (PCB) layout.

It demonstrates the application of electronic circuit design principles to temperature sensing and measurement systems.

## Objectives

- Understand the operating principle of thermocouple sensors.
- Study low-voltage sensor signals and signal conditioning.
- Design a thermocouple-based temperature measurement circuit.
- Analyze circuit behavior through simulation.
- Develop electronic schematics and PCB layouts.
- Document the hardware design process.

## Working Principle

A thermocouple generates a small voltage based on the temperature difference between its measurement junction and reference junction through the Seebeck effect.

This voltage can be processed by a signal conditioning circuit to obtain a measurable electrical signal related to temperature.

The following diagram illustrates the general operating principle.

```mermaid
flowchart LR
    A["Temperature Input"] --> B["Thermocouple Sensor"]
    B --> C["Low-Level Voltage"]
    C --> D["Signal Conditioning"]
    D --> E["Measurement Output"]
```

## Design Workflow

```mermaid
flowchart TD
    A["System Requirements"] --> B["Circuit Design"]
    B --> C["Multisim Simulation"]
    C --> D["Circuit Evaluation"]
    D --> E["Altium Schematic"]
    E --> F["PCB Layout"]
    F --> G["Technical Documentation"]
```

## Tools and Technologies

| Tool | Application |
| --- | --- |
| NI Multisim | Electronic circuit simulation |
| Altium Designer | Schematic capture |
| Altium Designer | PCB layout and hardware design |
| Microsoft Word | Technical documentation |
| Microsoft PowerPoint | Project presentation |

## Project Components

| Component | Description |
| --- | --- |
| Circuit Simulation | Multisim simulation model |
| Schematic Design | Electronic circuit schematic |
| PCB Design | Printed circuit board layout |
| Technical Report | Project theory and design documentation |
| Presentation | Project summary and presentation materials |

## Engineering Concepts

The project explores several fundamental concepts in electronic engineering:

- Thermoelectric effects
- Temperature sensing
- Analog signal conditioning
- Electronic circuit analysis
- Sensor interfacing
- Schematic capture
- PCB design and routing
- Hardware design documentation

## File Formats

| Extension | Description |
| --- | --- |
| `.ms14` | NI Multisim circuit simulation |
| `.SchDoc` | Altium schematic document |
| `.PcbDoc` | Altium PCB design document |
| `.docx` | Technical report |
| `.pptx` | Project presentation |

## Getting Started

### Prerequisites

- NI Multisim
- Altium Designer
- Microsoft Office or compatible document viewer

### Clone the Repository

```bash
git clone https://github.com/thanhzkx/Design-a-temperature-measurement-circuit-using-a-thermocouple-.git
```

### Run the Circuit Simulation

1. Open NI Multisim.
2. Navigate to `THERMO/simulation/`.
3. Open `THERMO.ms14`.
4. Start the circuit simulation.
5. Observe and analyze the circuit output.

### Review the Hardware Design

1. Open Altium Designer.
2. Locate the schematic and PCB documents.
3. Open the `.SchDoc` file to inspect the circuit.
4. Open the `.PcbDoc` file to inspect the PCB layout.
5. Review component placement and electrical connections.

## Potential Applications

Thermocouple-based temperature measurement systems can be applied to:

- Industrial temperature monitoring
- Electronic instrumentation
- Thermal measurement systems
- Embedded sensor systems
- Laboratory measurement equipment
- Industrial automation

## Future Improvements

- Experimental hardware validation
- Temperature calibration
- Cold-junction compensation evaluation
- Measurement accuracy assessment
- Noise reduction and signal optimization
- Microcontroller integration
- Digital temperature monitoring

## Academic Context

This repository documents an academic electronics design project at Ho Chi Minh City University of Technology (HCMUT), Vietnam National University Ho Chi Minh City.

The project is intended for educational purposes and engineering portfolio documentation.

---

<p align="center">
  <b>Electronics • Sensor Systems • Hardware Engineering</b>
</p>
