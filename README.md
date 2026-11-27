# Apollyon FM

**Solar-powered FM radio | Electrical and Computer Engineering project**

Apollyon FM is a hardware design project combining FM radio reception, embedded control and solar battery charging. The design is organized into two custom printed circuit boards (PCBs), developed in KiCad.

## Hardware architecture

| Subsystem | Main components | Purpose |
| --- | --- | --- |
| FM receiver | RDA5807M | FM radio reception and audio output |
| Embedded control | XIAO ESP32-C3 | Microcontroller interface to the FM receiver and user controls |
| User interface | Rotary encoder, potentiometer, 3.5 mm audio jack | User input and audio connectivity |
| Solar charging | CN3791, CEM4435A, 68 µH inductor | Switching solar battery charging circuit with an MPPT input |
| Protection and indicators | Polyfuse, SS24 diodes, LEDs | Circuit protection and status indication |

## Repository structure

- [`hardware/solar-power/`](hardware/solar-power/) — KiCad schematic, PCB layout and project settings for the solar charging board.
- [`hardware/radio-control/`](hardware/radio-control/) — KiCad schematic, PCB layout and project settings for the radio and embedded control board.
- [`manufacturing/legacy/`](manufacturing/legacy/) — earlier Gerber and drill exports dated April 2026. These are historical fabrication files and have not been verified against the current PCB layouts.

## Design tools and files

- KiCad 10.0: schematic capture and PCB layout.
- `.kicad_sch`: editable circuit schematic.
- `.kicad_pcb`: editable PCB layout.
- `.kicad_pro`: project configuration.
- `.gbr`, `.gbrjob`, `.drl`: fabrication data.

To inspect the designs, open the relevant `.kicad_pro` file in KiCad 10 or a compatible later version. The schematic and PCB files contain placed symbol and footprint data. Editing or updating custom parts may require installing the original external libraries locally; see [library notes](hardware/LIBRARIES.md).

Before fabrication, run electrical and design rule checks (ERC/DRC), verify component footprints and regenerate Gerber and drill files from the intended PCB revision.

## Project status

This repository documents the available hardware design files. Firmware, prototype photographs and experimental measurements are not included in this archive. Functional performance and fabrication readiness have not been independently verified.

## Credits and licensing

The designs reference third-party component symbols and footprints. Standalone third-party libraries are not included in this repository package. See the library notes for dependency information. No project-wide open-source license has been assigned at this stage.
