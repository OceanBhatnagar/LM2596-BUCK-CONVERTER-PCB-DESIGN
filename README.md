<div align="center">

# LM2596 Buck Converter PCB Design

**2-Layer Altium Designer DC-DC Step-Down Voltage Regulator Layout & Hardware Documentation**

[![EDA](https://img.shields.io/badge/EDA-Altium_Designer-A5915F?style=for-the-badge&logo=altiumdesigner&logoColor=white)](https://www.altium.com/altium-designer)
[![Regulator](https://img.shields.io/badge/IC-LM2596SX--ADJ%2FNOPB-CC0000?style=for-the-badge)](SCHEMATICS.png)
[![PCB](https://img.shields.io/badge/PCB-2--Layer_SMD_%2B_THT-2E7D32?style=for-the-badge)](LAYOUT.png)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#overview) • [Visual Showcase](#visual-showcase) • [Architecture](#architecture) • [Hardware & BOM](#hardware--bom) • [Repository Structure](#repository-structure) • [Usage & Manufacturing](#usage--manufacturing) • [Roadmap](#roadmap)

</div>

---

## Overview

This repository documents a **2-layer DC-DC buck converter PCB** designed in **Altium Designer** around the **Texas Instruments LM2596SX-ADJ/NOPB** 150 kHz step-down switching regulator (`3 A`, `4.5 V – 40 V` input range, 5-Pin TO-263 `KTT0005B_L` package).

The board integrates input overcurrent protection (`F1`), series Schottky reverse-polarity protection (`D1`), bulk and high-frequency input decoupling (`C1`, `C2`), a freewheeling Schottky catch diode (`D2`), LC output filtering (`L1`, `C3`, `C4`), a status LED circuit (`LED1`), and a vertical 2-position 6.35 mm output header (`J2` labeled `+5` / `GND`).

### At-a-Glance Specifications

| Parameter | Specification (From Design Files) |
| :--- | :--- |
| **Core Regulator IC** | `LM2596SX-ADJ/NOPB` (5-Pin TO-263 / `KTT0005B_L`, 150 kHz, up to 3 A, 4.5–40 V input) |
| **Input Protection** | `0468.500NR` board-mount fuse (`500 mA`, `63 VAC/VDC`) + `SS34-E3/57T` Schottky (`40 V`, `3 A`) |
| **Input Filtering** | `100 nF` (`C1`) + `1000 µF` schematic / `470 µF 25 V` BOM electrolytic (`C2`) |
| **Output Stage** | `SS34-E3/57T` catch diode (`D2`) + `L1` (`100 µH` schematic) + `C3`, `C4` (`1000 µF` schematic / `470 µF 25 V` BOM) |
| **Output Interface** | `J2` (`350428-1`, 2-position vertical 6.35 mm header: Pin 1 `+5`, Pin 2 `GND`) |
| **PCB Stackup** | 2-layer FR-4 (Top red / Bottom blue copper), green solder mask, white silkscreen |
| **EDA Tool** | Altium Designer |

---

## Visual Showcase

### Schematic (`SCHEMATICS.png`)
![LM2596 Buck Converter Schematic](SCHEMATICS.png)

### 2-Layer PCB Layout (`LAYOUT.png`) & 3D Render (`3D VIEW.png`)
| 2-Layer Copper Layout | 3D PCB Render |
| :---: | :---: |
| ![2-Layer PCB Layout](LAYOUT.png) | ![3D PCB Render](3D%20VIEW.png) |

---

## Architecture

The circuit follows a classic non-synchronous buck converter topology with input protection and always-on enable (`~ON/OFF` tied to `GND`):

```mermaid
flowchart LR
    VCC["VCC Input Net"] --> F1["F1: 0468.500NR (500 mA Fuse)"]
    F1 --> D1["D1: SS34-E3/57T (Series Schottky)"]
    D1 --> C_IN["C1 (100 nF) + C2 Input Filter"]
    C_IN --> VIN["U1 Pin 1 (+VIN): LM2596SX-ADJ/NOPB"]
    GND_CTRL["GND (Pins 3, 5 ~ON/OFF, 6 Tab)"] -.-> VIN
    VIN --> SW["U1 Pin 2 (OUT Switch Node)"]
    D2["D2: SS34-E3/57T (Catch Diode to GND)"] --> SW
    SW --> L1["L1 Inductor (100 uH sch)"]
    L1 --> C_OUT["C3 + C4 Output Filter"]
    C_OUT --> J2["J2: 350428-1 (+5 / GND Header)"]
    C_OUT --> LED["LED1: LTST-C190KSKT"]
    C_OUT -->|"FB (Pin 4)"| VIN
```

---

## Hardware & BOM

The project uses 9 unique BOM line items (12 total components) documented in [`Bill of Materials.xlsx`](Bill%20of%20Materials.xlsx).

| Designator | Part / Comment | Package / Footprint | Qty | Role |
| :--- | :--- | :--- | :---: | :--- |
| `U1` (`U?`) | `LM2596SX-ADJ/NOPB` | TO-263 5-Pin (`KTT0005B_L`) | 1 | 150 kHz step-down switching regulator |
| `F1` | `0468.500NR` | SMD Fuse (`FP-0468-MFG`) | 1 | 500 mA / 63 V input overcurrent protection |
| `D1`, `D2` | `SS34-E3/57T` | DO-214AB (`FP-95402-MFG`) | 2 | Series input diode (`D1`) & buck catch diode (`D2`) |
| `C1` | `100nF` | `CAPC1005X55X30LL05T10` | 1 | High-frequency input bypass capacitor |
| `C2`, `C3`, `C4` | `1000uF` *(470 µF 25 V in BOM desc.)* | SMD Aluminum (`FP-FPG-MFG`) | 3 | Bulk input (`C2`) & output (`C3`, `C4`) filtering |
| `L1` | `100uH` *(0603 33 nH in BOM desc.)* | `INDC1608X90X30LL10T20` | 1 | Buck energy storage inductor |
| `LED1` | `LTST-C190KSKT` | 2-Pin SMD (`LTST-C190KSKT_V`) | 1 | Yellow output status indicator |
| `R1` | `RC0201FR-0710KL` | 0201 *(unassigned in BOM/PCB)* | 1 | 10 kΩ current-limiting resistor |
| `J2` | `350428-1` | Vertical 2-Pos 6.35 mm (`FP-350428-1-MFG`) | 1 | Regulated output header (`+5` / `GND`) |

> [!NOTE]
> See [docs/HARDWARE.md](docs/HARDWARE.md) for the complete Altium `LibRef` inventory, `U1` / `J2` pinout tables, 2-layer routing notes, and Rev 2 design review observations.

---

## Repository Structure

```text
LM2596-BUCK-CONVERTER-PCB-DESIGN/
├── .gitignore                  # Altium/EDA temporary & Office lock ignores
├── 3D VIEW.png                 # Altium 3D board render
├── Bill of Materials.xlsx      # Exported Altium BOM (Bill of Materials-Schematic1)
├── LAYOUT.png                  # 2-layer PCB routing view (top/bottom copper)
├── LICENSE                     # MIT License
├── README.md                   # Project overview & hardware summary
├── SCHEMATICS.png              # Schematic capture export
└── docs/
    └── HARDWARE.md             # Full BOM breakdown, pinout tables & Rev 2 review notes
```

---

## Usage & Manufacturing

1. **Inspect the BOM:** Open [`Bill of Materials.xlsx`](Bill%20of%20Materials.xlsx) to review manufacturer descriptions, Altium `LibRef` identifiers, and component footprints before procurement.
2. **Review Schematic & Copper Layers:** Cross-check [`SCHEMATICS.png`](SCHEMATICS.png) against [`LAYOUT.png`](LAYOUT.png) and [`3D VIEW.png`](3D%20VIEW.png) for component placement, pin-1 orientation markers, and `+5` / `GND` header polarity on `J2`.
3. **Address Rev 2 Checks Before Fabrication:** Verify the items listed in [docs/HARDWARE.md](docs/HARDWARE.md#4-design--bom-review-notes-for-rev-2) (feedback divider for `-ADJ` vs. fixed `5.0 V` variant, `L1` power inductor sizing, `R1` footprint/ground return, and `VCC` input pad/connector) in Altium Designer prior to generating Gerbers.

---

## Engineering Highlights & Roadmap

### Highlights
- **Input Protection:** Combines a board-mount fuse (`F1`) and a 40 V / 3 A Schottky diode (`D1`) upstream of the regulator.
- **2-Layer Compact Layout:** Keeps high-current switching loops (`C2`, `D2`, `U1`) tight while providing a large top-layer copper pad for the `U1` TO-263 thermal tab (`Pin 6 GND`).
- **Standardized Export Package:** Includes schematic capture, 2-layer layout view, 3D render, and Altium-generated Excel BOM.

### Planned Enhancements (Rev 2)
- [ ] Add a voltage-setting resistor divider on `FB` (Pin 4) for `LM2596SX-ADJ/NOPB` (or switch to `LM2596SX-5.0/NOPB`) for true 5.0 V regulation.
- [ ] Replace the 0603 inductor footprint (`L1`) with a properly rated 33–100 µH shielded SMD power inductor.
- [ ] Assign an SMD footprint for `R1`, route `LED1` + `R1` cleanly to `GND`, and align `C2`–`C4` capacitance values between schematic and BOM.
- [ ] Add a physical input terminal block (`VCC` / `GND`) and upload native Altium source files (`*.PrjPcb`, `*.SchDoc`, `*.PcbDoc`) plus Gerber/NC Drill fabrication outputs.

---

<div align="center">

**Designed by [Ocean Bhatnagar](https://github.com/OceanBhatnagar)** • Licensed under the [MIT License](LICENSE)

</div>
