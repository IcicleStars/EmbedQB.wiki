# Welcome to the EmbedQB Wiki

**EmbedQB** is a low-power, low-latency, wearable IoT kinematics platform designed to provide real-time mechanical feedback to solo quarterbacks and throwing athletes.

---

## 1. Problem Statement
Amateur and prospective athletes training solo lack affordable, quantifiable, and real-time biomechanical feedback to identify errors in their mechanics. Current workflows require recording practice sessions and performing retrospective video reviews or investing in prohibitive commercial systems. This introduces significant evaluation latency, prevents real-time mechanical adjustments during drills, and allows improper throwing habits to become ingrained—elevating the risk of repetitive-strain injuries.

## 2. Core Solution
EmbedQB utilizes the onboard 6-axis IMU of the Seeed Studio XIAO MG24 Sense to capture linear acceleration and angular velocity directly from the throwing arm. Signals are processed locally on-device to deliver immediate correction cues without offloaded compute lag.

## 3. Engineering Objectives & Success Metrics
* **High-Fidelity Event Capture:** Sustained sampling rate of $\ge 400\text{ Hz}$ during rapid impulse windows with zero dropped sample buffers.
* **Low-Latency Noise Filtering:** Attenuation of high-frequency skin/strap vibrations using an on-device Exponentially Weighted Moving Average (EWMA, $\alpha \approx 0.4\text{-}0.6$) while preserving dynamic acceleration peaks.
* **Real-Time Mechanical Feedback:** End-to-end alert latency under $500\text{ ms}$ from throwing release to feedback actuation.

## 4. Team Roles & Responsibilities
* **Mehar Saini:** Hardware Integration & Wearable Design — Sensor casing, elastic forearm mounting, and physical coupling stability.
* **Reykjavik Salvador:** Embedded Firmware & Digital Signal Processing — Onboard IMU configuration, state machine burst sampling, EWMA digital filtering, and timing optimization.
* **Pavan Sanagana:** Data Analysis & System Validation — Throwing test execution, data verification, threshold tuning, and kinematic metric evaluation.