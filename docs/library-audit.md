# Library review — 2026-12-14

## Scope and reproducible results

Original source: `Mutuc(6).zip`, current (non-history) project. Reviewed all five used custom symbol libraries, both used custom footprint libraries, both unused USB downloads, four external STEP files, native schematic symbol caches and the 48 placed footprints (14 unique footprint IDs). Standard library identifiers were inventoried; a byte-for-byte comparison with a KiCad 10 installation was not possible. All five embedded custom symbol maps match their standalone maps in pin number, name, electrical type and attachment coordinates. All three instances of custom footprints (U2, SW1, SW2) match their library in pad number, shape, position and size.

| Component | Electrical / mechanical check | Provenance / disposition |
|---|---|---|
| U1 STM32C071K8T6 | All 32 primary pins agree with ST DS14693 Rev. 2 fig. 6 (GP LQFP32). 32-pad standard QFP, 0.8 mm pitch. Alternate-function table and firmware not fully audited. | Custom symbol, no explicit SamacSys marker; authorship not established. Standard KiCad footprint ID. |
| U2 SP3238EEA-L/TR | All 28 pin assignments agree with MaxLinear table 1 p. 5. Pad geometry matches supplied design note (2.0 × 0.45 mm; pitch 0.65 mm; row centers 7.30 mm). | Included SP3238E.zip README documents a datasheet-derived custom symbol/footprint. Separate STEP origin not established. Corrected library file name to match footprint ID. |
| U5 ME6211A33PG-N | P-version pinout is 1 GND, 2 VIN, 3 VOUT; matches PCB. SOT-89-3. A series internally enabled, not an externally controlled shutdown variant. Check thermal budget before ordering. | Custom symbol; origin not established. Corrected description and removed tracking URL. |
| Y2 SX1M40.000M10F30TNN | 4 pins; OE/GND/OUT/VDD mapping and PCB nets internally consistent with standard XO convention; product listing confirms 40 MHz, 2016, CMOS and enable. Exact manufacturer pin drawing not independently opened; mechanical/pin-1 verification remains. | Custom symbol; origin not established. Existing datasheet pointed to C271750 (switch); corrected to C2901616 product reference. |
| SW1/SW2 B3FS-1000P | Four 1.6 × 1.4 mm pads, row-center separation 7.9002 mm, in-row pitch 4.4998 mm. PCB ties 1+2 and 3+4 separately. The OMRON datasheet identifies a 6 × 6 mm SPST-NO switch; verify terminal-pair diagram and recommended land pattern before ordering. Screenshot of the manufacturer drawing could not be retrieved. | LCSC-style footprint value `KEY-SMD_4P-L6.0-W6.3-P4.50-LS8.0`, LCSC C271750 and STEP header strongly suggest distributor CAD; no explicit redistribution licence included. Symbol origin not established. |
| U3 USBLC6-2SC6 | Standard library symbol `USBLC6-2P6`, overridden value and SOT-23-6 footprint. PCB matches functional pinout: 1↔6 D−, 3↔4 D+, 2 GND, 5 VBUS. | Standard KiCad library IDs; verify against KiCad 10 installed copies. |
| J12 USB-C | Actual PCB uses standard GCT USB4105 family footprint, not either downloaded USB footprint. Confirm exact MPN and mechanical fit before ordering. | Unused Shouhan C2765186 and USB4085-GF-A C7095263 files excluded from staging. |

## Distribution

No explicit SamacSys text marker found in the used custom library files. This is not evidence that redistribution is permitted. Some footprints and STEP file names point to distributor CAD workflows. Four external STEP files were excluded: B3FS, SP3238E, STM32C071 and Shouhan USB-C. The provided renders may still depict third-party STEP models, so their distribution status is still unverified. The documentation-only starter excludes ECAD and images, retains the original CERN-OHL-W-2.0 text (normalized text verified against Feldgeist Buddy V2), and does not claim that unverified third-party files are licensed by the project. Official KiCad library data is under CC BY-SA 4.0 with a design-file exception; see the upstream terms below.

## Next steps / blockers

- Establish origin/permissions of four custom symbols and B3FS footprint, or independently recreate them from datasheets; if replaced, update embedded definitions, recheck nets/pads and run ERC/DRC.
- Confirm Y2 and switch manufacturer's diagrams, final USB-C part number and exact land pattern. No KiCad CLI was installed in this review environment; no actual KiCad import, ERC, DRC, SI analysis or hardware test was performed.
- The current native POWER schematic already says ME6211; the supplied AMS1117 screenshot is older. Do not publish that screenshot as current. Images retain prior NYRA/MUTUC artwork; rename after final artwork decision. MUTEC is also the name of an existing German audio-electronics company. No formal trademark clearance was performed; retain MUTEC only as a working name until checked.
- The public `Ti2i1/MUTEC` repository was subsequently initialized with documentation. This audit records the earlier local review, not a manufacturing or licensing clearance.

## References

- ST STM32C071 DS14693, fig. 6: https://www.st.com/resource/en/datasheet/stm32c071k8.pdf
- MaxLinear SP3238E, table 1 p. 5, package p. 17: https://www.maxlinear.com/ds/sp3238e.pdf
- Microne ME6211 V24, p. 4: https://datasheet.lcsc.com/datasheet/pdf/2e38f224df60ee711932c8b19481b4da.pdf?productCode=C428904
- SCTF SX1M40.000M10F30TNN: https://www.lcsc.com/product-detail/C2901616.html
- OMRON B3FS: https://components.omron.com/eu-en/datasheet_pdf/A113-E1.pdf
- ST USBLC6-2: https://www.st.com/content/st_com/en/technical-documents/DS4260.html
- KiCad library licence: https://www.kicad.org/libraries/license/
- Existing MUTEC company: https://www.mutec-net.com/impressum.php
