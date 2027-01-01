# Millimeter-Wave Ultrawideband Antenna With Hybrid-Mode Resonance Including Microstrip Line, Slot, Patches, and Quasi-Monopole Modes

[All four designs](README.md) · [Download the HFSS project](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/uwb_hybrid_mode_antenna.aedt) · [Read the paper](https://doi.org/10.1109/LAWP.2024.3361902)

![Exploded view of a 6 × 6 mm antenna element showing two rectangular patches, four shorted ring strips, a slotted ground plane and an open-ended microstrip feed.](antenna-overview.svg)

This Ansys HFSS project models a single **6 × 6 mm millimeter-wave antenna**. An open-ended microstrip line couples energy through a slot in the ground plane to two rectangular patches and four shorted ring strips. The vias that connect the strips to ground support a quasi-monopole mode. Together with the microstrip, slot and patch resonances, this mode widens the impedance bandwidth.

The authors measured a **−10 dB fractional impedance bandwidth above 69.4%** and a **3 dB gain bandwidth of 24.25–47.9 GHz** on the fabricated prototype.

## Element geometry

The drawing shows the nominal dimensions of the `proposed` design. The plan views share the same orientation so you can see where the feed crosses the slot.

| Feature | Dimensions in the model |
| --- | --- |
| Rectangular patches | Two, each 2.40 × 1.70 mm, separated by 0.60 mm |
| Ring strips | Four, each 1.95 × 0.80 mm with a 1.00 × 0.40 mm opening |
| Shorting vias | One per ring strip, 0.50 mm in diameter |
| Ground-plane slot | 5.50 × 0.32 mm |
| Microstrip feed | 2.05 × 0.30 mm input section and 1.98 × 0.20 mm open-ended section |
| Copper thickness | 0.035 mm |

## Comparing the model with the paper

The model uses a wave port at the board edge. For comparison with Fig. 7, use the simulated curve **without the connector**. The project and the paper also differ in their material specifications.

| Layer | Thickness | HFSS project | Paper, Section II-A |
| --- | --- | --- | --- |
| Upper substrate | 0.762 mm | Rogers RT/duroid 5880 | TLY-5 |
| Bonding layer | 0.200 mm | RO4450 | RO4450F |
| Lower substrate | 0.100 mm | Rogers RO4350 | RO4350B |

The upper substrate has a relative permittivity of 2.2 in both cases. Its loss tangent is 0.0009 in the project and 0.0015 in the paper. The bonding layer has a relative permittivity of 3.52 in the project and 3.55 in the paper.

## Run the model

1. Download [uwb_hybrid_mode_antenna.aedt](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/uwb_hybrid_mode_antenna.aedt) and open it in Ansys Electronics Desktop. The project was saved in version 2020 R1.
2. Select `proposed` (Driven Modal) and run the validation check. The design has one 50 Ω wave port and a radiation boundary.
3. Under **Analysis**, run setup `30` and its discrete sweep `Sweep1`. The adaptive frequency is 30 GHz. The sweep covers 20–50 GHz at 100 linearly spaced frequencies.
4. Under **Results**, open `S Parameter Plot 1` for input reflection and `Z Parameter Plot 1` for the real and imaginary parts of the input impedance. Use `Realized Gain Plot 9` for realized gain versus frequency and select θ = 0° and φ = 0° for broadside.

The project also includes eight single-frequency setups. Solver output is excluded from this repository. Run the relevant analyses locally to populate the plots.

## Citation

Jiawang Li, Yuanwei Zhu, Yitong Shi, Yun Hu, and Wei Hong, “Millimeter-Wave Ultrawideband Antenna With Hybrid-Mode Resonance Including Microstrip Line, Slot, Patches, and Quasi-Monopole Modes,” *IEEE Antennas and Wireless Propagation Letters*, vol. 23, no. 5, pp. 1533–1537, May 2024. [doi:10.1109/LAWP.2024.3361902](https://doi.org/10.1109/LAWP.2024.3361902)
