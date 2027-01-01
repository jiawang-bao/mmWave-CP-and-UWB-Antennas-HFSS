# Broadband Circularly Polarized Magnetoelectric Dipole Antenna and Array for K-Band and Ka-Band Satellite Communications

[All four designs](README.md) · [Standalone element](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/ME_Dipole_Element.aedt) · [Element with coaxial launch](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/ME_Dipole_Element_Coax.aedt) · [4 × 4 array](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/ME_Dipole_Array_4x4.aedt) · [Read the paper](https://doi.org/10.1109/TAP.2022.3140507)

![Exploded view of the 4 × 4 magnetoelectric dipole array with a detail of one radiator, its asymmetric cross-slot and the corporate feed network.](me-array-overview.svg)

These three Ansys HFSS projects model a right-hand circularly polarized magnetoelectric (ME) dipole and a **4 × 4 array** for K-band and Ka-band satellite communications. A microstrip line couples energy through two unequal, tapered slots in the ground plane. Four patches, each shorted to ground by a via, form the radiator. The asymmetric patches and slots work together to produce circular polarization.

The paper reports a measured **−10 dB impedance bandwidth of 17.26–34.63 GHz** and a **3 dB axial-ratio bandwidth of 19.25–29.25 GHz** for the fabricated array.

## Choose a project

| HFSS project | Board size | What to explore |
| --- | --- | --- |
| [ME_Dipole_Element.aedt](ME_Dipole_Element.aedt) | 7.5 × 7.5 mm | The standalone radiator and its input impedance. The optional `ParametricSetup1` varies the board side length from 7 to 8 mm in 0.5 mm steps. |
| [ME_Dipole_Element_Coax.aedt](ME_Dipole_Element_Coax.aedt) | 21.25 × 7.5 mm | A single radiator with an extended microstrip line and a coaxial launch. |
| [ME_Dipole_Array_4x4.aedt](ME_Dipole_Array_4x4.aedt) | 30 × 45 mm | A 30 × 30 mm radiating aperture with 7.5 mm element spacing, a 16-way corporate feed and an input connector. |

![Two single-element models drawn to the same scale, showing the extended feed and coaxial launch on the right.](element-comparison.svg)

The two views overlay the copper patches, the dark cross-slot and the teal feed line. The coaxial model adds 13.75 mm of board length. It also changes the input line width from 0.42 to 0.38 mm and shortens the smaller slot by 0.1 mm. Both changes matter when comparing the two models.

## Geometry and materials

The project variables for slot length are reversed relative to Fig. 1 of the paper. In HFSS, `l2` is the long slot and `l1` is the short slot.

| Model | Long slot | Short slot | Open-ended microstrip section |
| --- | --- | --- | --- |
| Standalone element | 5.4 mm | 2.6 mm | 2.58 × 0.20 mm |
| Element with coaxial launch | 5.4 mm | 2.5 mm | 2.58 × 0.20 mm |
| Array | 5.2 mm | 2.7 mm | 2.48 × 0.15 mm |

All three projects use a 1.524 mm upper substrate, a slotted copper ground plane, a 2.1 mil (0.05334 mm) FR-25 bonding film and a 0.127 mm Rogers RO3003 lower substrate. The copper is 0.035 mm thick. The upper substrate is named `Taconic TLC (tm)` in HFSS and TLY-32 in the paper. Both specify a relative permittivity of 3.2 and a loss tangent of 0.003.

## Run the models

1. Open one project in Ansys Electronics Desktop. The files were saved in **2023 R1**.
2. Select `HFSSDesign1` (HFSS Modal Network) and run the validation check. Each model has a single-mode wave port referenced to 50 Ω and a radiation boundary.
3. Analyze `Setup1` and the corresponding discrete sweep below. The repository includes report definitions. Run the analyses locally to generate the results.

| Project | Adaptive frequency | Sweep | Frequency range | Points |
| --- | --- | --- | --- | --- |
| Both single elements | 28 GHz | `Sweep1` | 16–37 GHz | 100 |
| 4 × 4 array | 25 GHz | `Sweep` | 15–36 GHz | 150 |

Under **Results**, open `S Parameter Plot 1` for input reflection. For axial ratio and right-hand circularly polarized realized gain versus frequency, open `Realized Gain Plot 1` in either single-element project or `Axial Ratio Plot 1` in the array project.

> **Coaxial model only.** The additional setup named `29GHz` has an adaptive frequency of **45 GHz** in the original file. Check its frequency before using it. The broadband sweep above belongs to `Setup1`.

## Citation

Jiawang Li, Yun Hu, Lei Xiang, Weiyang Kong, and Wei Hong, “Broadband Circularly Polarized Magnetoelectric Dipole Antenna and Array for K-Band and Ka-Band Satellite Communications,” *IEEE Transactions on Antennas and Propagation*, vol. 70, no. 7, pp. 5907–5912, July 2022. [doi:10.1109/TAP.2022.3140507](https://doi.org/10.1109/TAP.2022.3140507)
