# Release preparation — 2026-12-14

## Changes to the uploaded archive

- Preserved the native project, all four schematic sheets, and PCB electrical design.
- Added relative symbol and footprint library tables for the five used custom symbol libraries and the two used custom footprint libraries.
- Removed three absolute Windows paths to optional STEP models from the PCB and any external model references in copied custom footprints.
- Excluded KiCad local preferences, `.history` (including its internal Git history), backups, unused USB footprint downloads, duplicate component archives and external STEP files.
- No copper, pad definitions, schematic connectivity or board artwork intentionally changed.

## Custom ECAD provenance

| Library | Evidence in upload | Action before public hardware release |
|---|---|---|
| SP3238E | Original component archive README describes a custom data-sheet-based symbol and hand-solder footprint; separate STEP origin not established. | Verify that current files match the original independently authored design. |
| STM32C071K8T6 | Custom symbol, standard KiCad LQFP footprint. | Confirm symbol provenance or replace with independently authored / official KiCad symbol. |
| ME6211A33PG-N | Custom symbol with LCSC reference, standard SOT-89 footprint. | Confirm symbol provenance. |
| SX1M40.000M10F30TNN | Custom symbol with LCSC reference, standard crystal footprint. | Confirm symbol provenance and correct datasheet link. |
| B3FS-1000P | Custom symbol and footprint, LCSC part metadata. | Confirm both sources or replace with independently authored / official equivalents. |

No explicit SamacSys marker was found in the inspected custom library text. This does not establish licensing or provenance. The source ZIP contains external STEP models with unverified distribution permissions. They are not needed for electrical editing and were omitted from staging. Check embedded definitions too before publication; merely deleting separate libraries does not remove them from native KiCad files.

## Technical release gate

KiCad 10 is required by the file format. KiCad CLI was not available in the preparation environment; ERC/DRC and actual project import have not been run. Verify connector pinouts, component selections and footprints, final artwork, electrical constraints, and output files before ordering. Firmware is not part of the uploaded archive.

## Follow-up audit

See [library audit](library-audit.md) for updated results and metadata fixes. No electrical geometry or routing changes were made.
