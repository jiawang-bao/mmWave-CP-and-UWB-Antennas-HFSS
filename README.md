# Millimeter-Wave Antennas and Arrays

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-E97826)](LICENSE.md) [![Citation guide](https://img.shields.io/badge/Citation-Papers-1674B8)](#publications)

For noncommercial use only. Please cite the [paper for each design you use](#publications).

Explore **eight Ansys HFSS projects** from four papers on circularly polarized (CP) and ultrawideband (UWB) antennas. The first two studies pair a single element with a 4 × 4 array. The UWB studies cover a hybrid-mode element and a triple-mode PCB array.

[Download all eight projects, four guides and seven drawings](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/archive/refs/heads/main.zip)

| Design guide | HFSS project downloads | Paper |
| --- | --- | --- |
| [Stacked CP antenna](stacked-cp.md) | [Element](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/cavity_antenna_unit.aedt) · [Array 0](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/cavity_antenna_unit_array_0.aedt) · [Array 30](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/cavity_antenna_unit_array_30.aedt) | [IWS 2021](https://doi.org/10.1109/IWS52775.2021.9499712) |
| [CP magnetoelectric dipole](me-dipole.md) | [Element](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/ME_Dipole_Element.aedt) · [Coaxial launch](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/ME_Dipole_Element_Coax.aedt) · [4 × 4 array](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/ME_Dipole_Array_4x4.aedt) | [TAP 2022](https://doi.org/10.1109/TAP.2022.3140507) |
| [Hybrid-mode UWB antenna](hybrid-mode.md) | [6 × 6 mm element](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/uwb_hybrid_mode_antenna.aedt) | [AWPL 2024](https://doi.org/10.1109/LAWP.2024.3361902) |
| [Triple-mode UWB array](triple-mode-array.md) | [4 × 4 array](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/UWB_Array_4x4.aedt) | [TCPMT 2024](https://doi.org/10.1109/TCPMT.2024.3355364) |

Open `proposed` in the hybrid-mode project and `HFSSDesign1` in the other seven files. Each guide lists the saved analysis settings and explains how the model compares with the paper. Run the models locally to generate solution data. The measured results below come from the published prototypes.

## [Stacked CP antenna and two array feeds](stacked-cp.md)

Four driven patches excite a square radiator through a stacked structure. The two 4 × 4 arrays share a 22 × 22 mm aperture with a 5.5 mm pitch. Compare the [single element](stacked-element.svg) and [feed networks](array-feeds.svg) to see how the traces change between the two arrays. The suffixes `0` and `30` are project labels. Use an angular gain plot to determine the beam direction.

[![Oblique view of the 16 equal square radiators and plan view of the driven patches inside the shared via fences.](stacked-array.svg)](stacked-cp.md)

## [Circularly polarized magnetoelectric dipole](me-dipole.md)

An asymmetric cross-slot excites four shorted patches. Compare the [two element models](element-comparison.svg) to see how the coaxial launch changes the feed. The fabricated K- and Ka-band array has a measured **3 dB axial-ratio bandwidth of 19.25–29.25 GHz**.

[![Exploded view of the 4 × 4 magnetoelectric dipole array with a detail of one radiator, its asymmetric cross-slot and the corporate feed network.](me-array-overview.svg)](me-dipole.md)

## [Hybrid-mode UWB element](hybrid-mode.md)

A microstrip line couples through a slot to two patches and four shorted ring strips. The vias support a quasi-monopole mode that broadens the impedance response. The measured **3 dB gain bandwidth is 24.25–47.9 GHz**.

[![Exploded view of a 6 × 6 mm antenna element showing two rectangular patches, four shorted ring strips, a slotted ground plane and an open-ended microstrip feed.](antenna-overview.svg)](hybrid-mode.md)

## [Triple-mode UWB PCB array](triple-mode-array.md)

A 16-way microstrip divider feeds the 4 × 4 array on a 30 × 45 mm board. The microstrip, slot and shorting vias support three resonances. The fabricated array has a measured **−10 dB impedance bandwidth of 28.44–59 GHz** and a **peak gain of 17.9 dBi**.

[![Exploded view of the 4 × 4 PCB antenna array showing the shorted and parasitic strips, slotted ground plane and 16-way microstrip feed.](uwb-array-overview.svg)](triple-mode-array.md)

## Publications

Please cite the paper associated with each model, guide or drawing you use, including when you report simulation results. The [citation file](CITATION.cff) includes full author lists and publication details.

| Project or design | Corresponding paper |
| --- | --- |
| `cavity_antenna_unit.aedt`, `cavity_antenna_unit_array_0.aedt` and `cavity_antenna_unit_array_30.aedt` | [Millimeter Wave Broadband Circularly Polarized Antenna and Array with Stacked Structure](https://doi.org/10.1109/IWS52775.2021.9499712) · IEEE IWS, 2021 |
| `ME_Dipole_Element.aedt`, `ME_Dipole_Element_Coax.aedt` and `ME_Dipole_Array_4x4.aedt` | [Broadband Circularly Polarized Magnetoelectric Dipole Antenna and Array for K-Band and Ka-Band Satellite Communications](https://doi.org/10.1109/TAP.2022.3140507) · IEEE TAP, 2022 |
| `uwb_hybrid_mode_antenna.aedt` | [Millimeter-Wave Ultrawideband Antenna With Hybrid-Mode Resonance Including Microstrip Line, Slot, Patches, and Quasi-Monopole Modes](https://doi.org/10.1109/LAWP.2024.3361902) · IEEE AWPL, 2024 |
| `UWB_Array_4x4.aedt` | [Low-Profile UWB Millimeter-Wave Antenna Array Under Triple Resonant Modes Based on PCB Technology](https://doi.org/10.1109/TCPMT.2024.3355364) · IEEE TCPMT, 2024 |
