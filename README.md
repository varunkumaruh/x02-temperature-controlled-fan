# X02 — Temperature-Controlled Fan

Analog LM35-based temperature sensing and PWM fan-speed control, with KiCad PCB design.

**Repository status:** Documentation and original project visuals. Native design/source files are not included.

![Circular PCB 3D preview](images/pcb-3d.png)

## Overview

An automatic cabinet-fan controller using an LM35 temperature sensor, oscillator/control-waveform circuitry and an LM358 comparator stage. The design varies fan speed with temperature through a MOSFET PWM driver rather than a programmable microcontroller.

## Key features

- Analog temperature sensing (LM35, nominal 10 mV/°C)
- Temperature-dependent PWM control
- MOSFET fan drive
- Compact circular PCB design
- Schematic, simulation and layout workflow

## System architecture

```mermaid
flowchart LR
    A["LM35 temperature sensor"] --> B
    B["Oscillator and control waveform"] --> C
    C["LM358 comparator / PWM"] --> D
    D["MOSFET switch and cabinet fan"]
```

## Tools and technologies

KiCad, analog circuit simulation, LM35 sensor, LM358 and MOSFET switching stage.

## Project outputs

### KiCad schematic showing sensor/VCO, waveform generator and comparator stages

![KiCad schematic showing sensor/VCO, waveform generator and comparator stages](images/kicad-schematic.png)

### Circular PCB layout

![Circular PCB layout](images/pcb-layout.png)

### Circuit simulation with switching and ramp-like waveforms

![Circuit simulation with switching and ramp-like waveforms](images/simulation-waveforms.png)

### Manufacturing-layer preview

![Manufacturing-layer preview](images/gerber-preview.png)

## Validation and limitations

The post reports error-free ERC/DRC and describes gradual speed increase above about 40°C as an example. The recovered simulation and PCB screenshots document design development. Measured fan speed, temperature calibration and hardware testing results are unavailable.

## Repository contents

- `images/` — original recovered project visuals, renamed for clarity.
- `docs/technical-notes.md` — design flow, review notes and verification checklist.
- `docs/image-sources.json` — original image URLs, dimensions and checksums.
- `.gitignore` — temporary files and local secrets.

## Reproducing the project

The available blog material is sufficient to inspect the project, but not to build or reproduce it. To complete this repository, add the original files listed below:

- KiCad project, schematic and board files
- Simulation model and exact component values
- Gerbers, drills and bill of materials
- ERC/DRC reports and temperature-versus-duty-cycle measurements

## Credits

Varunkumar U H (project portfolio).

Original project publication: [Trace — project post](https://uhvarunkumar.wordpress.com/2026/02/11/x02-temperature-controlled-fan/).

The images reproduce the original blog attachments without alteration. No open-source license has been assigned; confirm the applicable rights and contributor permissions before redistribution.
