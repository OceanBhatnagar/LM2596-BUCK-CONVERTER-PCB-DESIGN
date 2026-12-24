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
