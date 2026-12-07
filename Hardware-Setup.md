# System Evaluation & Benchmarks

EmbedQB was evaluated across a labeled dataset of **335 feature observations** collected from hip-mounted trials across three motion categories.

---

## 1. Dataset Composition

| Class | Observations ($N$) | Collection Protocol |
| :--- | :---: | :--- |
| **Good Form** | 124 | Controlled throwing motions **emphasizing** proper hip rotation |
| **Bad Form** | 111 | Intentionally altered mechanics (e.g. arm-only throws, off-axis sway) |
| **Idle** | 100 | Stationary stances and walking movements |
| **Total** | **335** | Balanced across classes |

---

## 2. Event Detection Threshold Sweep

Sweeping the sliding-window energy threshold $\tau$ over archived recordings established $\tau = 25.0$ as the optimal operating point between sensitivity and false-positive rejection:

* **Trial-Level Recall:** $100.0\%$
* **Trial-Level Precision:** $66.7\%$
* **Trial-Level $F_1$-Score:** $80.0\%$

---

## 3. Classifier Comparison (5-Fold Stratified Cross-Validation)

All models were trained and evaluated on the same six kinematic features using 5-fold stratified cross-validation:

| Model | 5-Fold Stratified Accuracy | Notes |
| :--- | :---: | :--- |
| **Random Forest** | **$98.8\%$** | Captures nonlinear interactions among rotational and linear features |
| **RBF-Kernel SVM** | $94.6\%$ | Strong nonlinear baseline |
| **Logistic Regression** | $89.3\%$ | Linear baseline |

---

## 4. Limitations & Future Work

* **Subject Diversity:** Current validation data was collected from non-professional participants; future trials with proper coaching and professional input on good vs bad form needed to properly generalize thresholds and form boundaries.
* **End-to-End Latency Profiling:** Formal measurements of total wireless/wired feedback latency during live field drills remain an ongoing evaluation priority.
* **Full On-Device Inference:** Porting feature extraction and decision-tree inference directly onto the XIAO MG24 Sense will enable completely untethered BLE-only operation.