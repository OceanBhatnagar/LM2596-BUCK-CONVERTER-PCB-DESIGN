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

<p align="center">
  <img src="docs/images/architecture_roadmap.png" alt="System Architecture & Engineering Stack" width="100%" />
</p>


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
> See [docs/HARDWARE.md](#reference-hardware) for the complete Altium `LibRef` inventory, `U1` / `J2` pinout tables, 2-layer routing notes, and Rev 2 design review observations.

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
3. **Address Rev 2 Checks Before Fabrication:** Verify the items listed in [docs/HARDWARE.md](#reference-hardware) (feedback divider for `-ADJ` vs. fixed `5.0 V` variant, `L1` power inductor sizing, `R1` footprint/ground return, and `VCC` input pad/connector) in Altium Designer prior to generating Gerbers.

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


<a id="reference-hardware"></a>
<details>
<summary>Engineering reference — Hardware</summary>

# Hardware & BOM Reference

This document details the component inventory, pin connectivity, PCB layout characteristics, and engineering review observations extracted from `SCHEMATICS.png`, `LAYOUT.png`, `3D VIEW.png`, and `Bill of Materials.xlsx` (`Bill of Materials-Schematic1`).

---

## 1. Bill of Materials (`Bill of Materials-Schematic1`)

| Designator | Comment / Value | BOM Description | Footprint | Altium LibRef | Qty |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `C1` | `100nF` | — *(unspecified in BOM)* | `CAPC1005X55X30LL05T10` | `CMP-0001-00074-2` | 1 |
| `C2`, `C3`, `C4` | `1000uF` | `CAP ALUM 470UF 20% 25V SMD` | `FP-FPG-MFG` | `CMP-2000-06214-2` | 3 |
| `D1`, `D2` | `SS34-E3/57T` | `DIODE SCHOTTKY 40V 3A DO214AB` | `FP-95402-MFG` | `CMP-02539-000012-1` | 2 |
| `F1` | `0468.500NR` | `FUSE BOARD MOUNT 500MA 63VAC/VDC` | `FP-0468-MFG` | `CMP-08605-000076-1` | 1 |
| `J2` | `350428-1` | `CONN HEADER VERT 2POS 6.35MM` | `FP-350428-1-MFG` | `CMP-03369-000080-1` | 1 |
| `L1` | `100uH` | `Unshielded Wirewound Inductor, 33 nH, 350 mA, -55 to 150 degC, 0603 (1608 Metric), RoHS, Tape and Reel` | `INDC1608X90X30LL10T20` | `CMP-2000-05913-1` | 1 |
| `LED1` | `LTST-C190KSKT` | `LED Uni-Color Yellow, 75 mW, 30 mA, -30 to 85 degC, 2-Pin SMD, RoHS, Tape and Reel` | `LTST-C190KSKT_V` | `CMP-007-00025-2` | 1 |
| `R1` | `RC0201FR-0710KL` | `Fixed Resistor, Metal Glaze/thick Film, 0.05W, 10000ohm, 25V, 1% +/-Tol, 200ppm/Cel, Surface Mount, 0201` | — *(blank in BOM)* | `CMP-009-00177-1` | 1 |
| `U1` (`U?` on schematic) | `LM2596SX-ADJ/NOPB` | `Simple Switcher(R) Power Converter 150 kHz Step-Down Voltage Regulator, 3 A, 4.5 to 40 V, -40 to 125 degC, 5-Pin TO-263 (KTT), Green (RoHS & no Sb/Br), Tape and Reel` | `KTT0005B_L` | `CMP-2000-06545-1` | 1 |

**Total line items:** 9 (12 total components listed in BOM).

---

## 2. Pinout & Netlist Connectivity

### Regulator IC — `U1` / `U?` (`LM2596SX-ADJ/NOPB`, 5-Pin TO-263 `KTT0005B_L`)

| Pin | Name | Connected Net / Node | Role in Circuit |
| :---: | :--- | :--- | :--- |
| **1** | `+VIN` | Filtered input rail (after `F1`, `D1`, `C1`, `C2`) | Unregulated DC supply input |
| **2** | `OUT` | Switch node (`D2` cathode, `L1` input) | 150 kHz internal switch output |
| **3** | `GND` | `GND` | Ground reference |
| **4** | `FB` | Output rail (`+5` / `C3+` / `C4+` / `J2` Pin 1) | Voltage feedback sense input |
| **5** | `~ON/OFF` | `GND` | Active-low enable (tied to `GND` for always-on operation) |
| **6** | `GND` (Tab) | `GND` | Exposed TO-263 thermal/ground tab |

### Output Connector — `J2` (`350428-1`, 2-Position Vertical 6.35 mm Header)

| Pin | Label on PCB (`LAYOUT.png`) | Connected Net |
| :---: | :--- | :--- |
| **1** | `+5` | Regulated output rail (`L1` output, `C3+`, `C4+`, `FB`) |
| **2** | `GND` | Ground return |

---

## 3. PCB Layout & Physical Characteristics

Inspected from `LAYOUT.png` and `3D VIEW.png`:

- **Layer Stack:** 2-layer PCB (top copper shown in red, bottom copper shown in blue) with plated through-hole vias bridging top and bottom routing.
- **Solder Mask & Silkscreen:** Green solder mask with white silkscreen reference designators (`C1`–`C4`, `D1`, `D2`, `F1`, `L1`, `LED1`, `U1`, `J2`) and pin-1 polarity/orientation dots.
- **Assembly Mix:** Primarily surface-mount assembly (`C1` 0402/1005 metric, `C2`–`C4` SMD aluminum electrolytics, `D1`/`D2` DO-214AB, `F1` SMD fuse, `U1` TO-263, `LED1` SMD yellow LED, `L1` SMD chip inductor) paired with a single through-hole vertical 2-pin connector (`J2`).
- **Thermal Path:** `U1` uses its large top TO-263 tab pad (`Pin 6 GND`) on the top copper layer.

---

## 4. Design & BOM Review Notes (For Rev 2)

During inspection of the schematic, layout, and BOM files, the following discrepancies were identified and should be addressed before manufacturing a new board revision:

1. **Feedback Divider vs. Fixed 5 V Rail:** The selected regulator is `LM2596SX-ADJ/NOPB` (adjustable version, 1.23 V internal reference), yet `FB` (Pin 4) is tied directly to the output rail (`+5`) without a resistor feedback divider. A resistor divider is required on `FB` to regulate at 5.0 V with the `-ADJ` variant, or the IC should be swapped for the fixed `LM2596SX-5.0/NOPB`.
2. **Inductor (`L1`) Mismatch:** `SCHEMATICS.png` specifies `100uH`, whereas the BOM line item for `L1` maps to an 0603 `33 nH, 350 mA` wirewound inductor (`INDC1608X90X30LL10T20`), which appears on `LAYOUT.png` and `3D VIEW.png`. A 100 µH (or 33–68 µH) power inductor rated for the full buck ripple and load current is required for 150 kHz LM2596 operation.
3. **Output Indicator (`LED1` & `R1`) Wiring & Footprint:** In `SCHEMATICS.png`, both the anode path of `LED1` and pin 1 of `R1` (`10k`) tie back to the `+5` net rather than returning to `GND`. Additionally, `R1` (`RC0201FR-0710KL`) has a blank footprint cell in `Bill of Materials.xlsx` and is absent from `LAYOUT.png` and `3D VIEW.png`.
4. **Input Fuse (`F1`) vs. Regulator Rating:** `F1` (`0468.500NR`) is rated at `500 mA`, which limits continuous input current well below the 3 A switch rating of `LM2596SX-ADJ/NOPB` and `SS34` (3 A) diodes.
5. **Capacitor Value Label vs. BOM Part:** `SCHEMATICS.png` and the BOM `Comment` column list `C2`, `C3`, and `C4` as `1000uF`, while the BOM `Description` specifies `CAP ALUM 470UF 20% 25V SMD`.
6. **Input Connector & Unannotated Reference:** `VCC` is present as a net port on `SCHEMATICS.png` without a dedicated input connector footprint on the PCB, and `U1` is still annotated as `U?` in `SCHEMATICS.png` (resolved to `U1` on `LAYOUT.png`).


</details>
