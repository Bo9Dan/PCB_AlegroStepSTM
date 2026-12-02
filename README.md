# PCB AlegroStepSTM

Altium Designer hardware project with draft schematics and local symbol and footprint libraries.

## Status

Work in progress. This snapshot includes five schematic sheets and three harness files. No PCB layout (`.PcbDoc`) or manufacturing release is included. Altium compilation, electrical review, footprint verification, routing and manufacturing checks remain necessary before fabrication. CSV indexes are reference snapshots, not a verified production BOM.

## Contents

Design files are in `PCB_AlegroStepSTM/`:

| File | Purpose |
| --- | --- |
| `PCB_AlegroStepSTM.PrjPcb` | Altium project entry point |
| `TOP.SchDoc` | Top-level schematic |
| `Power.SchDoc` | Power schematic |
| `MCU.SchDoc` | MCU schematic |
| `Motor_Driver.SchDoc` | Motor driver schematic |
| `USB.SchDoc` | USB schematic |
| `*.Harness` | Harness definitions |
| `Symbols.SchLib`, `AbstractSymbols.SchLib` | Local schematic libraries |
| `Footprints.PcbLib` | Local footprint library |
| `LibraryIndex.csv`, `FootprintIndex.csv`, `SymbolMigration.csv` | Component indexes and migration reference |

## Open the project

1. Clone the repository or download its source archive.
2. Open `PCB_AlegroStepSTM/PCB_AlegroStepSTM.PrjPcb` in Altium Designer.
3. Use the included local libraries to resolve components and footprints.
4. Validate/compile the project and review all messages. The required Altium version has not been verified.

The project references a generated netlist under `Project Outputs for PCB_AlegroStepSTM/`. That directory is excluded from Git; regenerate the netlist in Altium when needed.

## Repository scope

The repository root is this `PCB` directory. Firmware and other parent-workspace folders are outside its scope. Local Altium history, previews, logs, generated outputs and engineering JSON reports are ignored and remain on the working machine. Native Altium binary files are stored without text conversion. Current files are small enough for ordinary Git; Git LFS is not required for this snapshot.

Publish only files selected by Git. Uploading the entire working folder as an archive would include ignored local files.

## Licensing

No redistribution or reuse license has been selected. Public visibility alone does not grant a reuse license. The project owner should choose the intended hardware/documentation license and confirm rights to included library content before public release.
