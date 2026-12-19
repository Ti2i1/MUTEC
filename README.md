<div align="center">

# MUTEC

**Motherboard USB-to-COM Embedded Controller**

USB-C to RS-232 · Built for hardware debugging.

A compact, STM32-based serial interface for motherboard COM headers, embedded systems and bench development.

![Hardware](https://img.shields.io/badge/hardware-STM32C071-263c53?style=flat-square)
![KiCad](https://img.shields.io/badge/KiCad-10-314cb0?style=flat-square)
![Status](https://img.shields.io/badge/status-ordering%20first%20prototype-df9b36?style=flat-square)
![License](https://img.shields.io/badge/license-CERN--OHL--W--2.0-35765b?style=flat-square)

[Overview](#overview) · [Hardware](#hardware) · [Interfaces](#interfaces) · [Board views](#board-views) · [Development](#development) · [License](#license)

</div>

![MUTEC prototype front view](docs/images/pcb-front.webp)

*Front view from an earlier development snapshot.*

![MUTEC Rev 1.0 rear PCB with final silkscreen artwork](docs/images/pcb_back.png)

*Rev 1.0 rear view — current KiCad preview with the completed silkscreen artwork.*

## Overview

MUTEC is a dedicated serial interface board built around the STM32C071 and an RS-232 line transceiver. It is intended to make motherboard serial ports and embedded hardware easier to access from a modern USB-C host, while leaving room for custom firmware and additional GPIO-based experiments.

Rather than relying on a fixed-function USB-to-UART bridge, the board uses a programmable microcontroller. The design includes a standard serial-control signal set, accessible expansion headers, a dedicated SWD header and test points for bench bring-up.

> **Current stage: Ordering / procurement (Rev 1.0).** The PCB layout and rear artwork are complete for the first prototype, and fabrication outputs are available. The next step is ordering the PCBs and components. Manufacturing review, assembly, firmware and hardware bring-up remain pending; this is not yet a tested or production-ready device. Component-library provenance and redistribution permissions have not all been independently verified; see [library audit](docs/library-audit.md). The native KiCad project retains its original working name, `Mutuc`.

## Hardware

```mermaid
flowchart LR
    USB[USB-C host] <-->|USB 2.0 data| ESD[USB ESD protection]
    ESD <-->|D+ / D−| MCU[STM32C071K8T6]
    MCU <-->|UART + control signals| PHY[SP3238E RS-232 transceiver]
    PHY <-->|RS-232| COM[2×5 COM header · DCE]
    USB -->|VBUS| LDO[3.3 V regulator]
    LDO --> MCU
    MCU --- GPIO[GPIO / I²C expansion]
    MCU --- SWD[SWD / BOOT0]
```

| | Design specification |
|:--|:--|
| Microcontroller | STM32C071K8T6 · LQFP-32 |
| RS-232 transceiver | MaxLinear SP3238EEA-L/TR · SSOP-28 |
| USB interface | USB-C, USB 2.0 data lines |
| USB ESD protection | USBLC6-2SC6 |
| Power | USB VBUS, ME6211A33PG-N 3.3 V regulator |
| PCB | Four copper layers, 73 × 36.5 mm, nominal 1.6 mm thick |
| Assembly | Hand-solder-oriented footprints, including 1206 passives |
| User interface | Two tactile switches, status and activity LEDs |
| Debug | SWD header and exposed test points |
| Expansion | Two 6-pin headers and a 4-pin I²C header |

## Interfaces

The main serial connector is a 2×5, 2.54 mm female header with DCE signal assignment. The PCB exposes RX, TX, RTS, CTS, DTR, DSR, DCD, RI and GND. Motherboard COM-header pinouts are not universally interchangeable: verify the target connector before connecting the board.

See the [connector reference](docs/interfaces.md) for pin numbering as recorded in the current PCB netlist. RS-232 pins use a different electrical interface from the MCU's logic-level GPIO.

## Board views

[Full-resolution rear view (Rev 1.0)](docs/images/pcb_back.png) · [Front view (earlier rendering)](docs/images/pcb-front.webp)

![PCB layout (development screenshot)](docs/images/pcb-layout.webp)

[Top copper](docs/images/top-copper.webp) · [Bottom copper](docs/images/bottom-copper.webp) · [All-layer view](docs/images/all-layer-view.webp) · [Schematic overview](docs/images/schematic-overview.webp) · [MCU schematic](docs/images/mcu-schematic.webp)

[Archived power schematic screenshot](docs/images/power-schematic-old.webp) (older revision; the native POWER sheet is authoritative).

## Development

The project is being developed with KiCad 10 and has entered the first-prototype ordering stage. The next milestone after procurement and assembly is a first working prototype, including USB enumeration, bidirectional serial communication and verification of the control signals.

- [x] MCU, power and peripherals schematic sheets
- [x] Initial four-layer PCB layout
- [x] Inventory custom libraries and compare embedded pin/pad definitions
- [ ] Resolve remaining library / image redistribution permissions and mechanical checks
- [x] Finalize Rev 1.0 rear artwork and silkscreen
- [x] Generate prototype fabrication and assembly outputs
- [ ] Complete ERC, DRC and manufacturing review before placing the order
- [ ] **Order Rev 1.0 PCBs and components (current stage)**
- [ ] Receive and assemble the first prototype
- [ ] Implement and test USB-to-RS-232 firmware
- [ ] Document electrical tests and release validated fabrication files

### Repository layout

```text
hardware/
  Mutuc/          Native KiCad project and hierarchical schematics
    production/   Prototype fabrication and assembly outputs
  libraries/      Project-specific symbols and footprints
docs/             Interface reference and development notes
LICENSE           CERN Open Hardware Licence v2 – Weakly Reciprocal
LICENSE-SCOPE.md  Scope of the hardware licence and third-party assets
```

Open `hardware/Mutuc/Mutuc.kicad_pro` in KiCad 10 with its standard libraries installed. The project-specific library tables use relative paths. The [prototype fabrication archive, BOM, placement data and IPC netlist](hardware/Mutuc/production/) are included for ordering preparation. These outputs are not a manufacturing sign-off; verify them against the final design and fabricator requirements before placing an order. Firmware is not yet included.

## Contributing

Design feedback, schematic and layout reviews, firmware ideas and bring-up notes are welcome. Please keep electrical assumptions and any unverified test results clearly marked.

## License

Original project-authored hardware design and documentation are released under the **CERN Open Hardware Licence Version 2 – Weakly Reciprocal (CERN-OHL-W-2.0)**. See [LICENSE](LICENSE) and [LICENSE-SCOPE.md](LICENSE-SCOPE.md).

**Development snapshot:** see [library audit](docs/library-audit.md) for unresolved library provenance and verification items. This is not a manufacturing sign-off. The front and some other development renders are from earlier snapshots; the Rev 1.0 rear image shows the current KiCad silkscreen. Some depicted component models have unverified provenance.

Third-party material remains subject to its own terms. MUTEC is an independent project and is not affiliated with or endorsed by the component manufacturers.

---

<div align="center">
Designed by Ti2i.3 / Gurkenmann · Developed with KiCad
</div>
