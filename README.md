
<h1 align="center">RF Power Amplifier Design</h1>

<p align="center">
  5.6 GHz Microwave Amplifier, Impedance Matching and RF Simulation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Keysight_ADS-Simulation-E7352C?style=flat-square">
  <img src="https://img.shields.io/badge/BFP740F-RF_Transistor-007ACC?style=flat-square">
  <img src="https://img.shields.io/badge/RF-5.6_GHz-15803D?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

An RF power amplifier design project operating at 5.6 GHz using the BFP740F transistor.

The project combines theoretical calculations, S-parameter analysis, stability evaluation, and transmission-line impedance matching using Keysight Advanced Design System (ADS).

## Key Features

- 5.6 GHz RF amplifier design
- S-parameter analysis
- K-Delta stability evaluation
- Smith Chart impedance matching
- Open-stub matching networks
- Maximum power gain optimization
- Theoretical and simulation comparison

## Circuit Design

### Amplifier Schematic

![Schematic](assets/images/schematic.png)

### Impedance Matching

| Input Matching | Output Matching |
| :---: | :---: |
| ![Input](assets/images/input-matching.png) | ![Output](assets/images/output-matching.png) |

### Smith Chart

| Input Smith Chart | Output Smith Chart |
| :---: | :---: |
| ![Input Smith Chart](assets/images/input-smith-chart.png) | ![Output Smith Chart](assets/images/output-smith-chart.png) |

## Simulation Results

### Stability Analysis

![Stability](assets/images/stability.png)

### S-Parameter Analysis

#### Before Impedance Matching

![Before Matching](assets/images/s-parameters-before.png)

#### After Impedance Matching

![After Matching](assets/images/s-parameters-after.png)

### Power Gain

![Power Gain](assets/images/gain-after-matching.png)

## Design Specifications

| Parameter | Value |
| :--- | :--- |
| Operating Frequency | 5.6 GHz |
| Transistor | BFP740F |
| Collector Voltage | 0.5 V |
| Collector Current | 18 mA |
| Reference Impedance | 50 Ω |
| Stability Factor K | 1.1373 |
| Determinant Magnitude | 0.34075 |
| Theoretical Maximum Gain | 14.62 dB |
| Simulated Forward Gain | Approximately 14.8 dB |

## Tools

| Software | Purpose |
| :--- | :--- |
| Keysight ADS | RF circuit design and simulation |
| Smith Chart Utility | Impedance matching |
| S-Parameter Simulator | Gain and stability analysis |

## Project Files

- `simulation/Ch4/` — Keysight ADS workspace
- `docs/Report.pdf` — Technical report
- `assets/images/` — Circuit design and simulation results

## Limitations

Noise figure, P1dB, IIP3, and maximum output power require further verification. Results are based on theoretical analysis and simulation rather than physical measurements.

---

<p align="center">
  Nguyen Minh Thanh
</p>
