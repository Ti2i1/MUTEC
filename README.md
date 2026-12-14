<div align="center">

# MUTEC

**Motherboard USB-to-COM Embedded Controller**

USB-C to RS-232 · Built for hardware debugging.

A compact, STM32-based serial interface for motherboard COM headers, embedded systems and bench development.

![Hardware](https://img.shields.io/badge/hardware-STM32C071-263c53?style=flat-square)
![KiCad](https://img.shields.io/badge/KiCad-10-314cb0?style=flat-square)
![Status](https://img.shields.io/badge/status-prototype%20in%20development-df9b36?style=flat-square)
![License](https://img.shields.io/badge/license-CERN--OHL--W--2.0-35765b?style=flat-square)

[Overview](#overview) · [Hardware](#hardware) · [Interfaces](#interfaces) · [Development](#development) · [License](#license)

</div>

## Overview

MUTEC is a dedicated serial interface board built around the STM32C071 and an RS-232 line transceiver. It is intended to make motherboard serial ports and embedded hardware easier to access from a modern USB-C host, while leaving room for custom firmware and additional GPIO-based experiments.

Rather than relying on a fixed-function USB-to-UART bridge, the board uses a programmable microcontroller. The design includes a standard serial-control signal set, accessible expansion headers, a dedicated SWD header and test points for bench bring-up.

> **Development status:** The PCB and schematic exist, but hardware bring-up, firmware and manufacturing validation are still pending. This is not a tested or production-ready device. The native KiCad project retains its original working name, `Mutuc`. This initial public repository contains the project overview and interface reference; editable hardware sources will be added after the component-library provenance review. Board images will be added when their distribution status is confirmed.

## Hardware

```mermaid
flowchart LR
    USB[USB-C host] <-->|USB 2.0 data| ESD[USB ESD protection]
    ESD <-->|D+ / D−| MCU[STM32C071K8T6]
    MCU <-->|UART + control signals| PHY[SP3238E RS-232 transceiver]
    PHY <-->|RS-232| COM[2×5 COM header · DCE]
    USB -->|VBUS| LDO[3.3 V regulator]
    LDO --> MCU
    LDO --> PHY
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

## Development

The project is being developed with KiCad 10. The next milestone is a first working prototype, including USB enumeration, bidirectional serial communication and verification of the control signals.

- [x] MCU, power and peripherals schematic sheets
- [x] Initial four-layer PCB layout
- [ ] Verify custom symbols, footprints and external asset permissions
- [ ] Finalize board artwork and silkscreen
- [ ] Complete ERC, DRC and manufacturing review
- [ ] Fabricate and assemble the first prototype
- [ ] Implement and test USB-to-RS-232 firmware
- [ ] Document electrical tests and release fabrication files

### Repository layout

```text
docs/             Interface reference
LICENSE           CERN Open Hardware Licence v2 – Weakly Reciprocal
LICENSE-SCOPE.md  Scope of the licence and third-party materials
```

The native KiCad project, firmware, artwork and fabrication outputs are not included in this initial public snapshot.

## Contributing

Design feedback, schematic and layout reviews, firmware ideas and bring-up notes are welcome. Please keep electrical assumptions and any unverified test results clearly marked.

## License

Original project documentation in this repository is released under the **CERN Open Hardware Licence Version 2 – Weakly Reciprocal (CERN-OHL-W-2.0)**. See [LICENSE](LICENSE) and [LICENSE-SCOPE.md](LICENSE-SCOPE.md).

Third-party material remains subject to its own terms. MUTEC is an independent project and is not affiliated with or endorsed by the component manufacturers.

---

<div align="center">
Designed by Ti2i.3 / Gurkenmann · Developed with KiCad
</div>
