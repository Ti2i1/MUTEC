# Connector reference

Source: uploaded `Mutuc.kicad_pcb`, snapshot dated 14 December 2026. Signal names below are taken from the PCB netlist and are not electrical test results. Confirm orientation, pinout, voltage limits and firmware before connecting external equipment.

| Pin | J5 · RS-232 (DCE) | J1 · expansion | J2 · expansion |
|---:|:---|:---|:---|
| 1 | DCD | VBUS (5 V nominal) | 3.3 V |
| 2 | DSR | A2 | C6 |
| 3 | RX | A3 | A8 |
| 4 | RTS | A4 | B2 |
| 5 | TX | A5 | C15 |
| 6 | CTS | GND | GND |
| 7 | DTR | — | — |
| 8 | RI | — | — |
| 9 | GND | — | — |
| 10 | Not connected | — | — |

| Pin | J3 · I²C | J6 · SWD |
|---:|:---|:---|
| 1 | GND | 3.3 V |
| 2 | 3.3 V | SWDIO |
| 3 | I2C1_SCL | SWCLK / BOOT0 |
| 4 | I2C1_SDA | GND |

J12 is the USB-C receptacle. CC1 and CC2 have separate nets; SBU1 and SBU2 are unconnected in the current design. The footprint is the KiCad GCT USB4105 family footprint; the final procurement MPN needs confirmation.

**Do not connect a logic-level UART directly to the RS-232 header.** Verify the motherboard header's pinout and cable orientation first.
