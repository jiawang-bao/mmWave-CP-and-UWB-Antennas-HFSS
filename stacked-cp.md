# Millimeter Wave Broadband Circularly Polarized Antenna and Array with Stacked Structure

[All four designs](README.md) · **Download HFSS models** · [Single element](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/cavity_antenna_unit.aedt) · [4 × 4 array `0`](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/cavity_antenna_unit_array_0.aedt) · [4 × 4 array `30`](https://github.com/jiawang-bao/mmWave-CP-and-UWB-Antennas-HFSS/raw/refs/heads/main/cavity_antenna_unit_array_30.aedt) · [Read the paper](https://doi.org/10.1109/IWS52775.2021.9499712)

The two arrays use the same **16 square radiators** and different microstrip feed networks. Each 2.6 × 2.6 mm radiator sits above four driven patches. Adjacent elements share rows of copper vias. The 5.5 mm pitch gives a **22 × 22 mm aperture**, excluding the connector section.

![Oblique view of the 16 equal square radiators and plan view of the driven patches inside the shared via fences.](stacked-array.svg)

## How the element produces circular polarization

A microstrip line couples energy through two unequal, crossed slots in the ground plane. The slots excite four driven patches. Two diagonally opposite patches have clipped corners. The rotating current on this layer couples to the square radiator above it. The paper identifies quasi-TM<sub>20</sub> and quasi-TM<sub>10</sub> modes at 22 and 28 GHz, respectively.

![Exploded single element and plan views of its square radiator, four driven patches, crossed slots and microstrip feed.](stacked-element.svg)

## What changes between the two arrays?

Both arrays use a single input and a corporate feed. In `30`, extra bends lengthen the traces feeding the second and fourth columns and the two branches on the right. The drawings look down from the radiating side with the input at the top. Gray slots show how the microstrip lines align with the ground apertures. The drawings omit the connector and simplify the bends.

![The two feed networks in the same orientation. Teal highlights the additional meanders in array 30.](array-feeds.svg)

**The suffixes are project labels.** Both wave ports use a 0° source phase. The saved gain and axial-ratio reports sample different directions. To determine the beam direction, plot realized gain against angle at the frequency of interest and locate the maximum.

## Open and run the models

Open `HFSSDesign1` in Ansys Electronics Desktop (AEDT). The versions below come from the project headers. Work on a copy if AEDT prompts you to upgrade. Each project contains the model and analysis definitions. Generate the solution data locally.

| Project | AEDT header | Adaptive frequency | Frequency sweep | Saved report direction |
| --- | --- | --- | --- | --- |
| [Single element](cavity_antenna_unit.aedt) | 2018.0 | 25 GHz | None | — |
| [Array `0`](cavity_antenna_unit_array_0.aedt) | 2023.1 | 26 GHz | 22–30 GHz, 15 points | θ = 0°, φ = 0° |
| [Array `30`](cavity_antenna_unit_array_30.aedt) | 2020.1 | 26 GHz | 22–30 GHz, 15 points | θ = 15°, φ = 0° |

1. Validate the design and solve `Setup1`. For either array, run the discrete `Sweep1` with field saving enabled.
2. In each array project, open **S Parameter Plot 1** for S₁₁ and **Realized Gain Plot 1** for right-hand circularly polarized realized gain and axial ratio. Select the same θ and φ in both array reports for a direct comparison.
3. For the patterns in Fig. 7, add discrete field solutions at **23 and 27 GHz**. The 15-point sweep skips both frequencies. Use `Infinite Sphere2` for the φ = 0° and 90° cuts.

## Model dimensions and published measurements

The illustrations follow the saved projects. The published prototype differs in element spacing and dielectric stack. Check these values before comparing a new solution with the measurements.

| Feature | Single-element project | Array projects | Paper, Section II |
| --- | --- | --- | --- |
| Cell width or array pitch | 5.5 mm | 5.5 mm | 6 mm |
| Feed substrate | RF-30, 0.127 mm | RF-30, 0.127 mm | RO3003, 0.127 mm |
| Middle substrate | RT/duroid 5880, 0.254 mm | RF-30, 0.254 mm | TLY-5, 0.254 mm |
| Upper substrate | RT/duroid 5880, 0.762 mm | RF-30, 0.250 mm | TLY-5, 0.762 mm |

The paper reports a **22–30 GHz** measured −10 dB impedance band, a **22–27.5 GHz** measured 3 dB axial-ratio band (22.2%) and a **15.7 dBi** peak gain for the fabricated 4 × 4 array.

## Citation

Jia Wang Li, Yun Hu, Lei Xiang, Zhi Hui Ma, and Wei Hong, “Millimeter Wave Broadband Circularly Polarized Antenna and Array with Stacked Structure,” *2021 IEEE MTT-S International Wireless Symposium (IWS)*, 2021. [doi:10.1109/IWS52775.2021.9499712](https://doi.org/10.1109/IWS52775.2021.9499712).
