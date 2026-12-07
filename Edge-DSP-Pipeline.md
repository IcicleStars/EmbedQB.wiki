# Edge DSP Pipeline

To provide low-latency feedback without saturating the host link with raw noise, EmbedQB performs signal conditioning and event segmentation directly on the XIAO MG24 Sense microcontroller.

---

## 1. Signal Conditioning: 12 Hz Butterworth Low-Pass Filter

Spectral characterization via Fast Fourier Transform (FFT) and Short-Time Fourier Transform (STFT) revealed that dominant hip-rotation throwing energy resides within the $1\text{-}15\text{ Hz}$ frequency band, while higher frequencies primarily reflect clothing jitter and sensor noise.

### Why Butterworth Over EWMA?
An Exponentially Weighted Moving Average (EWMA) was initially evaluated for its simplicity, but was replaced because:
* EWMA exhibits a gentle roll-off ($\approx -1\text{ dB}$ attenuation at $30\text{ Hz}$ vs. $\approx -17\text{ dB}$ for Butterworth), allowing high-frequency vibration to bleed into motion signals.
* EWMA introduces nonlinear phase lag that shifts and attenuates peak rotational impulses.
* A **2nd-order Butterworth low-pass filter** ($f_c = 12\text{ Hz}$ at $f_s = 416\text{ Hz}$) provides a maximally flat passband, preserves peak throwing amplitude, and achieves $\sim 40\text{ dB}$ noise rejection by $100\text{ Hz}$ in $O(1)$ time (5 multiplications per axis). Additionally, our researching found that it's a standard baseline filter for offline bio mechanical digital signal processing.

### Biquad Difference Equations (Direct Form II Transposed)

$$y[n] = b_0 x[n] + s_1[n-1]$$

$$s_1[n] = b_1 x[n] - a_1 y[n] + s_2[n-1]$$

$$s_2[n] = b_2 x[n] - a_2 y[n]$$

### Firmware Filter Coefficients

| Coefficient | Value |
| :--- | :--- |
| $b_0$ | `0.00726416` |
| $b_1$ | `0.01452832` |
| $b_2$ | `0.00726416` |
| $a_1$ | `-1.74484287` |
| $a_2$ | `0.77389952` |

Because gravity is retained in the low-pass filtered acceleration channels, stationary baseline acceleration magnitude remains near $1\text{ g}$.

---

## 2. Event Segmentation: $O(1)$ Sliding-Window Energy Detector

Rather than triggering on single-sample spikes, the firmware maintains a **20-sample circular buffer** ($\approx 48\text{ ms}$ at $416\text{ Hz}$) of filtered acceleration energy:

$$E[k] = \sum_{i=k-19}^{k} \left(a_x^2[i] + a_y^2[i] + a_z^2[i]\right)$$

* **Stationary Baseline:** $E[k] \approx 19.3$ (corresponding to $20$ samples at $\approx 1\text{ g}$).
* **Active Throw Peak:** $E[k] \approx 37.7+$ (yielding an approximate $2:1$ throw-to-idle energy ratio).
* **Trigger Threshold:** Candidate events are flagged when **$E[k] > 25.0$**, illuminating the onboard LED for immediate edge confirmation.
* **Debounce Cooldown:** A **$350\text{ ms}$ cooldown** prevents follow-through hip bounces from generating duplicate triggers (reducing 35 raw threshold crossings to 26 clean throws during field testing).