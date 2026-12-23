# Technical notes — X02 — Temperature-Controlled Fan

## Design flow

- LM35 temperature sensor
- Oscillator and control waveform
- LM358 comparator / PWM
- MOSFET switch and cabinet fan

## Working and design considerations

- At nominal sensitivity, 40°C corresponds to approximately 400 mV from the LM35. The actual circuit threshold depends on signal conditioning and component values.
- Comparing a control level with a periodic waveform generates a duty-cycle-dependent switching signal.
- The MOSFET acts as the fan switching device. Verify fan interface type, current rating, startup duty and transient protection on real hardware.
- PCB screenshots show a circular layout and a 3D preview; they do not establish fabrication.

## Evidence available

The post reports error-free ERC/DRC and describes gradual speed increase above about 40°C as an example. The recovered simulation and PCB screenshots document design development. Measured fan speed, temperature calibration and hardware testing results are unavailable.

## Reproduction checklist

- [ ] KiCad project, schematic and board files
- [ ] Simulation model and exact component values
- [ ] Gerbers, drills and bill of materials
- [ ] ERC/DRC reports and temperature-versus-duty-cycle measurements

## GitHub repository settings

- Suggested name: `x02-temperature-controlled-fan`
- Description: Analog LM35-based temperature sensing and PWM fan-speed control, with KiCad PCB design.
- Topics: analog-electronics, lm35, pwm, temperature-control, kicad, pcb-design

## Source and attribution

https://uhvarunkumar.wordpress.com/2026/02/11/x02-temperature-controlled-fan/

Original asset URLs are recorded in [image-sources.json](image-sources.json). No code, editable schematics or numerical results were invented.
