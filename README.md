# Wi-Fi CSI-based Personalized Digital Twin for Contactless Healthcare Monitoring

## Overview
This repository contains the implementation developed for the BSc thesis: **"RF-Based Personalized Digital Twin for Contactless Healthcare Monitoring Using Wi-Fi Channel State Information (CSI)"**.

The proposed framework utilizes commodity Wi-Fi infrastructure and passive CSI sensing to enable non-intrusive residential health monitoring. The system integrates three personalized monitoring subsystems:
1. Respiration Rate Estimation
2. Fall and Anomaly Detection
3. Motion-Aware Reliability Gating

These subsystems are unified within an interactive Digital Twin dashboard for real-time health visualization.

---

## Repository Structure
The repository is organized into two major components:

### A. Digital Twin Deployment Modules
These files implement the integrated healthcare dashboard and inference pipeline.

| File | Description |
| :--- | :--- |
| `Digital_Twin_Dashboard.py` | Main Streamlit application providing the Digital Twin interface and subsystem integration. |
| `respiration_DTG.py` | Respiration estimation pipeline including CSI phase processing, PCA feature extraction, and XGBoost inference. |
| `Anomaly_DTG.py` | Personalized fall and anomaly detection using the trained Autoencoder model. |

### B. Research, Training, and Evaluation Modules
These scripts contain the offline processing, model training, and evaluation procedures used throughout the thesis.

| File | Description |
| :--- | :--- |
| `Respiration.py` | Respiration feature extraction, model training, and evaluation. |
| `Fall_Detection.py` | Autoencoder training, threshold calibration, and anomaly analysis. |
| `Motion_Gate.py` | Binary 1D-CNN training and evaluation for STATIC/MOVING classification. |

---

## System Pipeline
The proposed framework follows the workflow below:

> **Wi-Fi CSI Acquisition** ➔ **Signal Processing** ➔ **Personalized Calibration** ➔ **Respiration Estimation** ➔ **Fall Detection** ➔ **Motion Gating** ➔ **Digital Twin Visualization**

---

## Features
* Contactless monitoring
* Passive Wi-Fi sensing
* Personalized calibration
* Unsupervised fall detection
* Motion-aware respiration reliability
* Single-device implementation using Raspberry Pi 4B
* LOS and NLOS evaluation
* Digital Twin dashboard integration

---

## Hardware Platform
* **Device:** Raspberry Pi 4B
* **Wi-Fi Chip:** Broadcom BCM43455c0
* **Framework:** Nexmon CSI Framework
* **Network:** 5 GHz Wi-Fi (80 MHz bandwidth)

---

## Note
To comply with GitHub storage limitations (100 MB max), raw CSI datasets (`.pcap` files) and trained models (`.keras`/`.h5`) are not included in this repository. These resources are available upon request or during the thesis demonstration.

---

## Citation
If this repository contributes to your research, please cite:

```text
Alaa M Alsagoutri, "Wi-Fi CSI-based Personalized Digital Twin for Contactless Healthcare Monitoring", Graduation Thesis, Misurata University, 2026.
