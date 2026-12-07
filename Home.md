# Welcome!

**EmbedQB** is a wearable Internet of Things (IoT) sensing system designed to deliver real-time, immediate biomechanical feedback on an athlete's football throwing form during solo practice.

Developed at the **University of California, Merced** for the course **CSE 157: Signal Processing for Internet of Things (IoT)** taught by Professor Shijia Pan and PhD Student Dong Li. Developed by **Reykjavik Salvador**, **Mehar Saini**, and **Pavan Sanagana**, EmbedQB aims to eliminate the cost barriers of professional motion capture and the delayed feedback loops of solo video review by using a compact, hip-mounted inertial measurement unit (IMU) paired with edge digital signal processing (DSP) and host-side machine learning.

---

## Navigation

* **[Hardware Setup](https://github.com/IcicleStars/EmbedQB/wiki/Hardware-Setup)**: Microcontroller specifications, LSM6DS3 IMU configuration, mounting orientation, and serial/BLE telemetry.
* **[Edge DSP Pipeline](https://github.com/IcicleStars/EmbedQB/wiki/Edge-DSP-Pipeline)**: 416 Hz real-time acquisition, 2nd-order 12 Hz Butterworth low-pass filtering, and $O(1)$ sliding window event segmentation.
* **[Machine Learning Pipeline](https://github.com/IcicleStars/EmbedQB/wiki/ML-Pipeline)**: Kinematic feature definitions, Random Forest classification, and the live Flask web dashboard.
* **[System Evaluation](https://github.com/IcicleStars/EmbedQB/wiki/System-Evaluation)**: Dataset composition, spectral analysis (FFT/STFT), threshold sweeps, and classifier comparisons.

---

## System Pipeline Overview

EmbedQB splits computation between an edge microcontroller (`src.ino`) and a host web application:

1. **Motion Sensing (Edge):** Samples 3-axis linear acceleration ($\pm 16\text{ g}$) and 3-axis angular velocity ($\pm 2000\text{ dps}$) at $416\text{ Hz}$.
2. **Signal Conditioning (Edge):** Applies a Direct Form II Transposed 2nd-order Butterworth low-pass filter ($f_c = 12\text{ Hz}$) across all six axes.
3. **Event Detection (Edge):** Tracks windowed acceleration energy across a 20-sample ($48\text{ ms}$) circular buffer in $O(1)$ time, flagging candidate throws when $E[k] > 25.0$ with a $350\text{ ms}$ cooldown.
4. **Feature Extraction (Host):** Computes six biomechanical features per segmented event window.
5. **Form Classification & Coaching (Host):** Classifies each throw as `good_form`, `bad_form`, or `idle` using a balanced Random Forest model and streams real-time cues to the Flask UI.