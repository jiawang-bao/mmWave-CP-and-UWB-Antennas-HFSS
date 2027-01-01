# Low-Profile UWB Millimeter-Wave Antenna Array Under Triple Resonant Modes Based on PCB Technology

[All four designs](README.md) · [Download the HFSS project](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/UWB_Array_4x4.aedt) · [Read the paper](https://doi.org/10.1109/TCPMT.2024.3355364)

![Exploded view of the 4 × 4 PCB antenna array showing the shorted and parasitic strips, slotted ground plane and 16-way microstrip feed.](uwb-array-overview.svg)

This Ansys HFSS project models the complete **4 × 4 millimeter-wave array** on a 30 × 45 mm PCB. A single input feeds 16 elements through a microstrip power divider. Each element couples through a slot in the ground plane. The slot, microstrip line and four shorting vias support the three resonant modes described in the paper.

The authors measured a **−10 dB impedance bandwidth of 28.44–59 GHz** and a **peak gain of 17.9 dBi** on the fabricated array.

## Array geometry

The illustration uses the nominal dimensions in `HFSSDesign1`. The radiating area spans 30 × 30 mm, with 7.5 mm between adjacent element centers. The remaining 15 mm of board length accommodates the input feed and connector.

| Feature | Value in the array model |
| --- | --- |
| Shorting strips | Four per element, 1.95 × 0.80 mm each |
| Parasitic strips | Four per element, 2.40 × 0.60 mm each |
| Shorting vias | Four per element, 0.30 mm diameter |
| Coupling slot | 6.70 × 0.43 mm per element |
| Substrates | 0.762 mm above the bonding film and 0.127 mm below the ground plane |
| Bonding film | FR-25, 10.5 mil (0.2667 mm) |
| Copper thickness | 0.035 mm |

The array uses a longer, wider slot than the isolated element in Fig. 1 of the paper. The project assigns Rogers RT/duroid 5880 to both substrates. The paper specifies TLY-5. Both use a relative permittivity of 2.2 and a loss tangent of 0.0009.

## Run the model

1. Download [UWB_Array_4x4.aedt](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/UWB_Array_4x4.aedt) and open it in Ansys Electronics Desktop. The project was saved in version 2020 R1.
2. Select `HFSSDesign1` (Driven Modal) and run the validation check. The design has one wave port referenced to 50 Ω and a radiation boundary.
3. Analyze `Setup1` and `Sweep1`. The adaptive frequency is 30 GHz. The discrete sweep runs from 25 to 60 GHz in 0.2 GHz steps (176 points).
4. Under **Results**, open `S Parameter Plot 1` for input reflection and `Realized Gain Plot 1` for broadside realized gain across the sweep. Use `Antenna Params Plot 1` to inspect radiation efficiency at the final adaptive pass.

The project includes eleven additional single-frequency setups. Solver output is excluded from this repository, so run the relevant analyses locally to populate the reports.

## Citation

Jiawang Li, Yuanwei Zhu, Huimin Liu, and Wei Hong, “Low-Profile UWB Millimeter-Wave Antenna Array Under Triple Resonant Modes Based on PCB Technology,” *IEEE Transactions on Components, Packaging and Manufacturing Technology*, vol. 14, no. 3, pp. 445–452, March 2024. [doi:10.1109/TCPMT.2024.3355364](https://doi.org/10.1109/TCPMT.2024.3355364)
