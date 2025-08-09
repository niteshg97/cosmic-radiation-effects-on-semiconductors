# ☄️ The AstroRay Explorers — Beamline for Schools (CERN) Proposal

**Project title:** *Our Research Aims to Assess How Cosmic Radiation Affect SRAM and Semiconductor Devices*  
**Team:** Nitesh Kumar, Shrinivas Velu, Md Asadullah Siddiqui, Saanvi Kataria, Yashu Gupta, Binita Roy, Krishna Kumar  
**Group:** The AstroRay Explorers — India  
**Contact:** ✉️ `niteshk.ug23.ee@nitp.ac.in`

---

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)  
![Beamline for Schools](https://img.shields.io/badge/Program-Beamline%20for%20Schools-lightgrey) ![Topic](https://img.shields.io/badge/Topic-SEU%20%7C%20Radiation%20Reliability-orange) ![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)

---

## 🧾 Executive summary
This repository contains the documentation, experiment design, DAQ & analysis plan, and outreach material for our **Beamline for Schools** proposal to measure **Single Event Upsets (SEUs)** induced by cosmic-ray secondaries (primarily muons) on modern SRAM (SOTB) devices. The materials include CAD for shielding and collimator, DAQ firmware, runbook, and Jupyter analysis notebooks prepared ahead of T9 muon-beam experiments at CERN. 🔬🛰️

> 📄 **Full proposal (PDF)** is available in `docs/` — see **Full Proposal** at the end of this README.

---

## 🎯 Motivation & scientific objectives
Modern semiconductor nodes are vulnerable to transient faults (SEUs) from energetic particles. We aim to:

- Quantify the **SEU cross-section (σ)** for SOTB SRAM chips under muon irradiation. 📈  
- Measure **voltage dependence** of SEU rates (nominal, -5%, -10%). ⚡  
- Characterize error modes: **single-bit, multi-bit, burst**, persistent vs transient. 🔍  
- Test shielding/geometry mitigation strategies to reduce SEU incidence. 🛡️

---

## 🧰 What we prepared for the beamline experiments
We designed, built and validated all subsystems necessary for a reproducible and safe beamline campaign:

### 🏗 Mechanical & shielding prep
- **Collimator CAD** + piled lead blocks (slit ≈ 50×50 mm) for muon window. 🧱  
- **DUT fixture** for up to 6 SOTB SRAM chips; two chips can be placed behind extra lead as controls. 🧩  
- **Motorized x–y stage** with ±0.1 cm repeatability for systematic scans. 🎛️

### 🔔 Detector & trigger chain
- **Plastic scintillator paddles** read by SiPM/PMT for coincidence triggers. ⚡  
- **Germanium detectors** to study muonic X-rays (complementary diagnostics). 🔎  
- **FPGA / logic unit** to implement trigger gating and reduce backgrounds. 🧠

### 🧾 DUT & readout
- **SOTB SRAM board** wired via shift registers for parallel read/write at high rates. ⬛  
- **VLSI/board tester interface** and control firmware to initialize patterns and stream readbacks. 🖥️

### 📊 Data acquisition & logging
- Timestamped event logs: beam pulse IDs, trigger counts, readback snapshots. ⏱️  
- Redundant logging (local SSD + network host). 💾  
- Pre/post irradiation baselines to flag latent/faulty bits. ✅

### 🧪 Calibration & pre-beam validation
- Dark runs and repeated baseline SRAM checks at multiple voltages. 🌙  
- Detector coincidence timing calibration (TDC-like checks). ⌛  
- Mock lab “beam” tests (radioactive sources / LED pulsing) to verify DAQ. 🧪

### ⚖️ Safety & approvals
- Radiation safety plan, lead handling SOPs, and experimental run plan prepared for CERN briefings. 🦺

---

## 🧭 Experiment design (technical workflow)
1. **Pre-beam baseline**
   - Initialize SRAM pattern → repeated readbacks → baseline SEU statistics.  
2. **Irradiation**
   - T9 muon beam + collimator → expose DUT; measure flux via scintillators.  
   - Shielded control DUTs behind lead for background comparison.  
3. **Readout & event definition**
   - SEU = bit flip detected within defined read/hold cycles. Log timestamp, beam flux, temperature, UCC.  
4. **Parameter sweeps**
   - Vary exposure fluence, supply voltage, and DUT position.  
5. **Post-beam analysis**
   - Compute `σ = N_events / (Φ * N_bits)` and classify error modes. 📐

---

## 🧮 Data analysis plan (technical)
- **Preprocessing:** baseline subtraction, dead-channel masking, coincidence gating.  
- **Event detection:** bit-wise XOR between successive readouts, cluster adjacent flips for bursts.  
- **Cross-section estimation:** Poisson statistics, fluence normalization, dead-time correction.  
- **Voltage dependence:** fit σ(V) model; quantify sensitivity and uncertainty.  
- **Deliverables:** reproducible Jupyter notebooks, CSV/Parquet logs, figures.

---

## 📦 Deliverables
- ✅ SEU cross-section plots vs fluence & supply voltage  
- ✅ Error-mode classification (single, multi, burst)  
- ✅ Raw DAQ logs + processed event tables  
- ✅ Jupyter analysis notebooks (reproducible figures)  
- ✅ Final report and outreach slide deck

---

## 🖼️ Image assets 

## 📷 Beamline & Setup

<p align="center">
  <img src="images/fig_beamline_setup.jpg" alt="Beamline setup" width="80%">
</p> <img width="646" height="411" alt="Beamline Setup" src="https://github.com/user-attachments/assets/7a347125-d7b3-4c75-bda5-90747b0d7679" />

## 📷 Detector_arrangement

<p align="center">
  <img src="images/fig_detector_arrangement.png" alt="Detector arrangement" width="70%">
</p><img width="787" height="470" alt="Detector Arrangment" src="https://github.com/user-attachments/assets/20c07d47-9d11-4cf4-9622-7af947c56038" />

## 📄 Proposal Report

[📥 Download Proposal Report (PDF)](https://drive.google.com/file/d/1NLMnIQvNVEsLp5y8YoDCvgnbAeMI87on/view?usp=drive_link)



