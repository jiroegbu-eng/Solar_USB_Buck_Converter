
# Solar-to-USB Buck Converter

This project is a KiCad PCB design for a solar-powered buck converter that steps down a 12–20V DC solar input to a 5V USB output. The goal was to design a compact power board that could support off-grid IoT devices, sensor nodes, and small embedded electronics.

The project was built as part of my EDA portfolio to practice switch-mode power supply layout, component placement, PCB routing, ground pours, and clean design-rule validation.

## Project Motivation

Many field-deployed IoT systems need a simple and reliable way to generate 5V from a small solar panel. This board explores that idea using a practical LM2596-based buck converter design.

The portfolio angle for this project is simple:

> Built for Africa's off-grid reality — a compact solar-to-USB power stage for IoT sensor nodes and field-deployed electronics.

## Key Specifications

| Parameter | Value |
|---|---|
| Input Voltage | 12–20V DC |
| Output Voltage | 5V USB |
| Regulator | LM2596S-ADJ |
| Output Connector | USB Type-A |
| Input Connector | 2-pin screw terminal |
| Inductor | 100µH |
| Freewheel Diode | SS34 Schottky diode |
| Bulk Capacitors | 220µF input/output |
| Decoupling Capacitors | 100nF ceramic |
| PCB Tool | KiCad |
| Status | Schematic and PCB complete |

## Main Components

- LM2596S-ADJ buck regulator
- SS34 Schottky diode
- 100µH power inductor
- 220µF electrolytic capacitors
- 100nF ceramic decoupling capacitors
- 1kΩ and 3.1kΩ feedback resistors
- USB Type-A output connector
- 2-pin solar input screw terminal

## Design Overview

The circuit takes a 12–20V solar panel input and feeds it into an LM2596 adjustable buck regulator. The regulator drives a switching node connected to a Schottky diode and 100µH inductor. The output is filtered with a 220µF bulk capacitor and a 100nF ceramic capacitor before feeding the USB 5V output.

The feedback divider uses 1kΩ and 3.1kΩ resistors to set the output close to 5V.

Approximate output voltage:

```text
Vout = 1.23 × (1 + 3.1k / 1k)
Vout ≈ 5.04V
````

## PCB Layout Notes

The PCB layout was designed with switch-mode power supply layout practices in mind:

* Wide traces were used for the main power path.
* The diode, regulator, and inductor were placed close together to reduce the switching-loop area.
* Input and output capacitors were placed near the regulator and output connector.
* A ground pour was added to improve grounding and reduce impedance.
* The USB output section was kept separate and easy to identify.
* The design passed KiCad DRC with zero violations.

## Project Images

### Schematic

![Schematic](images/schematic.png)

### PCB Layout

![PCB Layout](images/pcb_layout.png)

### 3D View

![3D View](images/3d_view.png)

## Files Included

| File                                 | Description                  |
| ------------------------------------ | ---------------------------- |
| `Solar_USB_Buck_Converter.kicad_pro` | KiCad project file           |
| `Solar_USB_Buck_Converter.kicad_sch` | Circuit schematic            |
| `Solar_USB_Buck_Converter.kicad_pcb` | PCB layout                   |
| `Solar_USB_Buck_Converter.kicad_prl` | KiCad project local settings |
| `images/`                            | Project screenshots          |

## Current Status

Completed:

* Schematic design
* PCB layout
* Footprint assignment
* Ground pour
* 3D board view
* DRC validation with zero violations

Planned future improvements:

* Closed-loop transient simulation
* Output ripple measurement
* Efficiency calculation at different load currents
* Thermal review for the regulator
* Optional USB protection and input fuse

## What I Learned

This project helped me understand the practical layout concerns of switch-mode power supplies. The biggest lesson was that buck converters are not just about connecting the right components; placement and routing matter a lot. The switching loop, diode placement, inductor position, capacitor location, and ground return paths all affect how clean and reliable the design can be.

It also helped me get more comfortable moving from schematic capture to PCB layout, assigning footprints, routing power traces, adding copper pours, checking DRC results, and generating a 3D board preview.


