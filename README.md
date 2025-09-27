# RF Power Amplifier Design – 5.6 GHz (BFP740F)

## 📌 Description
This project designs and simulates a **microwave power amplifier** operating at 5.6 GHz using the **BFP740F transistor**. The amplifier is optimized for two cases:
- **Maximum Output Power**
- **Maximum Power Gain**

The design includes **impedance matching networks** for both input and output using ADS (Advanced Design System), with performance analysis on **gain, stability, linearity (P1dB, IIP3), and noise figure**.  

This work was developed as part of the **Microwave Engineering course project** at HCMUT.

---

## ⚡ Features
- Frequency: **5.6 GHz**
- Transistor: **BFP740F**
- Two design targets: maximum output power & maximum gain  
- Impedance matching with transmission lines & stubs (Smith Chart method)  
- Stability analysis using **K–Δ Test** and **μ Test**  
- Simulation of **S-parameters, Gain, NF, P1dB, IIP3**  
- Potential applications in Wi-Fi 5 (802.11ac), radar, and wireless communication systems  

---

## 📂 Project Structure
- **/docs** → Report and theoretical calculations  
- **/schematics** → Schematic diagrams in ADS  
- **/results** → Simulation results (S-parameters, gain plots, stability charts, Smith charts)  

---


## 🔬 Results
- Achieved maximum gain of **~28.97 dB** at 5.6 GHz  
- Matching networks successfully reduced reflection (|S11|, |S22| ≈ 0 at 5.6 GHz)  
- Amplifier verified **unconditionally stable** (K > 1, |Δ| < 1)  
- Noise Figure simulation pending transistor model refinement  

---

## 📘 Tools & Technologies
- **Keysight ADS (Advanced Design System)** – RF simulation & schematic design  
- **Smith Chart** – impedance matching design  
- **Mathematical Analysis** – S-parameters & stability criteria  

---

## 🏆 Applications
- Wireless communication (5 GHz Wi-Fi, 802.11ac)  
- Radar systems  
- High-frequency RF front-end modules  

---

## 👨‍💻 Authors
- Nguyễn Minh Thành – Simulation + Report  
- Huỳnh Ngọc Công Bình – Theoretical Analysis  
- Võ Tuấn Thành – Comments + Report  
- Phạm Duy Tân – Simulation  
- Nguyễn Bá Nhân – Comments  

(University Project – HCMUT, Aug 2025)
