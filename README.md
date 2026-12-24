# Dual-Rail Linear Power Supply (Rev 1.0)

A compact, low-noise AC-to-±DC dual-rail linear power supply built around the classic **LM317** / **LM337** complementary adjustable regulators. Designed to take a single **18 V AC** wall-wart input and deliver a clean, regulated **±12.6 V** bipolar supply for analog and audio stages such as [`fixed_gain_guitar_preamp`](https://github.com/zumar007/fixed_gain_guitar_preamp).

---

## Specifications

| Parameter | Value |
|---|---|
| **Input** | 18 V AC (half-wave dual-rail rectification via `D1` / `D2`) |
| **Output** | ±12.6 V DC regulated (`+V / GND / -V` on `J2` & `J3`) |
| **Regulators** | LM317 (positive) / LM337 (negative), TO-220 |
| **PCB Stackup** | 2-layer FR-4 (`F.Cu` signal & power routing, `B.Cu` solid `GND` plane) |
| **Board Dimensions** | 63.0 × 52.0 mm (4× M3 mounting holes, 56.0 × 45.0 mm pitch) |
| **Assembly** | Hybrid: SMD `0805` / `1206` / `SMA` (JLCPCB Basic Parts) + THT power & connectors |

---

## PCB 3D Renders

### Front (Component Side)
![PCB Front 3D Render](docs/pcb_front.png)

### Back (Solid GND Plane)
![PCB Back 3D Render](docs/pcb_back.png)

---

## Schematic

![Schematic](docs/schematic.svg)

Full vector schematic PDF: [docs/schematic.pdf](docs/schematic.pdf)

---

## DFM & Engineering Notes

- **JLCPCB Basic Parts Only (SMD):** Every surface-mount component (`R1`–`R4`, `C3`–`C8`, `D1`, `D2`) is selected exclusively from the JLCPCB Basic Parts catalog to avoid extended-part setup fees during SMT assembly.
- **DC-Bias Derating Mitigation (`C3`, `C4`):** Output decoupling capacitors `C3` and `C4` (10 µF) use `1206` 50 V X5R MLCCs (`C13585`, Samsung `CL31A106KBHNNNE`) instead of smaller `0805` packages to minimize effective capacitance loss under ±12.6 V DC bias.
- **No Via-in-Pad on SMD Footprints:** All `GND` stitching vias for SMD passives are offset outside the pads with short 0.4 mm trace stubs to prevent solder wicking and tombstoning during reflow.
- **Hybrid THT Strategy:** High-stress connectors (`J1` barrel jack, `J2` 2.54 mm pin socket, `J3` JST-XH 3-pin), high-capacitance bulk electrolytics (`C1`, `C2`), and TO-220 regulators (`U1`, `U2`) remain through-hole for mechanical robustness and straightforward heatsink mounting.
- **Consistent Output Pinout & Silkscreen:** Both `J2` and `J3` share the same top-to-bottom `+V / GND / -V` pin ordering, clearly marked on `F.Silkscreen`.

---

## Bill of Materials (Summary)

### SMD — JLCPCB SMT Assembly (Basic Parts)

| Reference | Qty | Value | Package | LCSC Part # | Notes |
|---|---:|---|---|---|---|
| `R1`, `R3` | 2 | 220 Ω | `0805` | `C17557` | Feedback reference resistor |
| `R2`, `R4` | 2 | 2 kΩ | `0805` | `C17604` | Output voltage set (~±12.6 V) |
| `C5`–`C8` | 4 | 100 nF | `0805` | `C49678` | Input / output HF decoupling |
| `C3`, `C4` | 2 | 10 µF (50 V) | `1206` | `C13585` | Samsung CL31A106KBHNNNE MLCC |
| `D1`, `D2` | 2 | M7 (1N4007) | `SMA` (`DO-214AC`) | `C95872` | 1 A, 1000 V rectifier diode |

### THT — Hand-Soldered

| Reference | Qty | Value / Part | Footprint | Notes |
|---|---:|---|---|---|
| `U1` | 1 | LM317 | `TO-220-3_Vertical` | Positive adjustable regulator |
| `U2` | 1 | LM337 | `TO-220-3_Vertical` | Negative adjustable regulator |
| `C1`, `C2` | 2 | 1000 µF | `CP_Radial_D12.5mm_P5.00mm` | Bulk filter electrolytic (≥35 V) |
| `J1` | 1 | DC Barrel Jack | `BarrelJack_Horizontal` | 18 V AC input |
| `J2` | 1 | 1×03 Pin Socket | `PinSocket_1x03_P2.54mm_Vertical` | Auxiliary `+V / GND / -V` header |
| `J3` | 1 | JST-XH 3-pin | `JST_XH_B3B-XH-A_1x03_P2.50mm_Vertical` | Primary `+V / GND / -V` output |
| `H1`–`H4` | 4 | M3 Mounting Hole | `MountingHole_3.2mm_M3` | NPTH, 56.0 × 45.0 mm grid |

---

## File Structure

```text
dual_rail_linear_psu/
├── rail_splitter_smd.kicad_pro       # KiCad 10 project (Rev 1.0 hybrid SMD/THT)
├── rail_splitter_smd.kicad_sch       # Schematic
├── rail_splitter_smd.kicad_pcb       # 2-layer PCB layout
├── fabrication-toolkit-options.json  # Fabrication Toolkit export settings
├── docs/
│   ├── pcb_front.png                 # 3D isometric front render
│   ├── pcb_back.png                  # 3D bottom render (GND plane)
│   ├── schematic.svg                 # Vector schematic (embedded)
│   └── schematic.pdf                 # Printable schematic PDF
├── .gitignore
└── README.md
```

---

## Verification Status

- **Schematic ERC (`kicad-cli sch erc`):** Passed — 0 errors.
- **PCB DRC (`kicad-cli pcb drc`):** Passed — 0 errors, 0 unconnected pads.
- **Manufacturing Readiness:** JLCPCB SMT BOM/CPL compatible (Basic Parts); production package exported locally via Fabrication Toolkit and distributed via [GitHub Releases](https://github.com/zumar007/dual_rail_linear_psu/releases/latest).
- **Hardware Validation:** Fabrication and bench bring-up pending.
