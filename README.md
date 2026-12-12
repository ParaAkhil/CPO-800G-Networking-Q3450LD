# Co-Packaged Optics for 800G Networking: NVIDIA Quantum-X800 Q3450-LD

Team project, M.Tech ICMP, IIT Hyderabad
Team: Manish, Gona Meghana, Para Akhil

This project studies the NVIDIA Quantum-X800 **Q3450-LD**, a liquid-cooled 800G switch that uses co-packaged optics (CPO). It covers two parts:

1. **Photonics:** a Ge-on-Si photodetector for the optical-to-electrical conversion at 1550 nm, simulated in Lumerical FDTD and CHARGE.
2. **Thermal:** the switch's hybrid liquid/air cooling, checked from first principles and with Ansys Icepak CFD.

## 1. Ge-on-Si photodetector (Lumerical)

![FDTD setup](figures/01_fdtd_setup.jpg)

**Optical absorption (FDTD).** A 1550 nm TE mode source was launched through the Si waveguide into the Ge absorber, and transmission was measured at the output monitor. Absorption was taken as A = 1 − T.

| Run | Wavelength range | Sim. time | Freq. points | Transmission | Absorbed in Ge |
|---|---|---|---|---|---|
| 1 | 1550 nm | 5000 fs | 5 | 0.23 | 77 % |
| 2 | 1.2–1.6 µm | 5000 fs | 100 | 0.0713 | 92.9 % |
| 3 | 1.5–1.6 µm | 15000 fs (dt factor 0.95) | 100 | 0.232 | 76.8 % |

![FDTD absorption result](figures/02_fdtd_absorption.jpg)

**Electrical response (CHARGE).** The FDTD generation profile was imported into a CHARGE model of the detector.

- The dark current (no illumination) was 0.31 pA, which gives a high signal-to-noise ratio.
- At full scale (1 / 2.216 × 10⁻¹⁶), the simulation errored. The scale factor was therefore reduced to 4.51 × 10⁹ for 1 µW input power.
- A 20 nm mesh override at the abrupt Ge/Si junction let the solver converge. The run reported 3.31 µA of photocurrent. The source-power normalisation still needs to be rechecked before this is quoted as a responsivity.

![CHARGE setup](figures/03_charge_setup.jpg)

## 2. Thermal adequacy of the hybrid cooling (Ansys Icepak)

The switch is rated at 4,300 W, with 85 % of the heat removed by liquid. The ASIC is about 1,500 W.

**Model:** a 75 × 75 mm silicon ASIC heat source, a 1 mm indium TIM (k = 80 W/m·K), and a 95 × 95 × 20 mm copper cold plate with 15 channels of 2 mm, cooled by PG25 coolant. Laminar flow (Re ≈ 388). Icepak AEDT 2025 R1.

![Icepak model](figures/04_icepak_model.jpg)

**Why exactly 85 % liquid:**

- Air alone cannot cool the ASIC. It needs R ≤ (105 − 40) / 1500 = 0.043 °C/W, but air with two fans gives about 0.59 °C/W, 13.7 times too high. So at least about 70 % of the heat must go to liquid.
- The remaining air-cooled load (fans, optics, board) is fixed at about 15 %.
- Above 85 % liquid, the coolant return temperature breaks its limit.

**Group 1: inlet temperature sweep (parallel flow, 1,500 W ASIC)**

| Inlet | T<sub>j</sub> | Margin to 105 °C | Return temperature |
|---|---|---|---|
| 35 °C | 68.2 °C | 36.8 °C | 48.4 °C, OK |
| 41.6 °C | 74.8 °C | 30.2 °C | 55.0 °C, at limit |
| 45 °C | 78.2 °C | 26.8 °C | 58.4 °C, **fails** the 55 °C limit |

At the stated 45 °C maximum inlet and full load, the coolant returns at 58.4 °C, above the 55 °C limit. The highest safe inlet is **41.6 °C**.

![Inlet sweep](figures/05_inlet_sweep.jpg)

**Group 2: channel width (35 °C inlet, constant mass flow)**

| Channel width | 0.5 mm | 1.0 mm | 1.5 mm | 2.0 mm |
|---|---|---|---|---|
| ASIC temperature | 79.3 °C | 78.1 °C | 75.0 °C | **71.2 °C** |

Wider channels win here: the larger wetted area at the die outweighs the lower heat-transfer coefficient, and the 2 mm width still meets the 10 PSI pressure-drop limit.

![Channel width study](figures/06_channel_width.jpg)

**Group 3: parallel vs. counter-flow**

| Case | Inlet | Flow | T<sub>j</sub> max | T<sub>j</sub> min | R<sub>cp</sub> (°C/W) |
|---|---|---|---|---|---|
| FC-1 | 35 °C | Parallel | 72.8 °C | 52.6 °C | 0.0252 |
| FC-2 | 35 °C | Counter | 64.4 °C | 35.9 °C | 0.0196 |
| FC-3 | 41.6 °C | Counter | 69.2 °C | 36.8 °C | 0.0184 |

Counter-flow (channels 1–7 one way, 8–15 the other) lowers the peak junction temperature by 8.4 °C and the cold-plate resistance by 22 %.

![Counter-flow results](figures/07_counter_flow.jpg)

## Findings

1. With a 45 °C inlet at full load, the return-temperature limit is broken. The CDU must supply ≤ 41.6 °C.
2. The 85 % liquid fraction is the only split that meets all three constraints.
3. 2 mm channels are the best width within the 10 PSI limit.
4. Counter-flow gives an 8.4 °C lower junction temperature than parallel flow.

## Tools

Lumerical FDTD, Lumerical CHARGE, Ansys Icepak (AEDT 2025 R1)
