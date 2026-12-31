# Neurotechnology & VR Engineering Portfolio
### Offline EEG Decoding → Closed-Loop BCI–VR Prototype

**Overview:** An independent engineering portfolio spanning **12 core projects across 3 milestones**. The work progresses from offline EEG signal decoding on public datasets to a real-time Brain–Computer Interface (BCI) controlling a Virtual Reality (VR) environment using a consumer EEG headset.

---

## Engineering Principles
- **Offline-First Validation:** Prove decoding pipelines statistically on public datasets before live hardware integration.
- **Math-First Implementation:** Apply linear algebra, probability, and spatial/spectral filtering directly in code.
- **Evidence-Gated Design:** Choose the final control paradigm (motor imagery, SSVEP, or blink/attention) based on measured online reliability.
- **Reproducibility:** Document calibration, accuracy, latency, and failure modes honestly.

---

## Project Breakdown

### Milestone 1 — Offline EEG Decoding
*Foundational signal processing, classification, and VR environment.*

| # | Project | Deliverable / Scope |
| :--- | :--- | :--- |
| **1.1** | EEG Signal Processing Notebook | Load public EEG data; compute PSD; isolate alpha/beta bands; inspect blink artifacts |
| **1.2** | Public Motor Imagery Classifier | Two-class CSP + LDA classifier validated via cross-validation |
| **1.3** | Unity Baseline Scene | Keyboard-controlled VR room ready for BCI input |
| *1.4* | *CSP From Scratch (Stretch)* | *NumPy implementation of Common Spatial Patterns verified against MNE* |

**Milestone 1 Gate:** End-to-end pipeline runs; above-chance accuracy on held-out trials (1 subject, 2 classes); Unity scene functional.

---

### Milestone 2 — Real-Time BCI → VR Bridge
*Live acquisition, real-time state decoding, and Unity communication.*

| # | Project | Deliverable / Scope |
| :--- | :--- | :--- |
| **2.1** | Live EEG Stream | Stable acquisition and logging via LSL/BrainFlow (Muse/OpenBCI) |
| **2.2** | Real-Time State Index | Sliding-window alpha/beta band power calibrated to rest vs. focus |
| **2.3** | BCI → Unity Bridge | Decoded state modulates a VR object (size/speed/brightness) at ≥1 Hz |
| **2.4** | Basic Latency Estimate | End-to-end acquisition-to-render latency measurement |

**Milestone 2 Gate:** Stable ≥5-minute live stream; visible VR response; documented calibration and latency.

---

### Milestone 3 — Closed-Loop BCI → VR Prototype
*Subject-specific decoding and closed-loop system evaluation.*

| # | Project | Deliverable / Scope |
| :--- | :--- | :--- |
| **3.1** | Subject Dataset | Cued trials collected for the selected paradigm |
| **3.2** | Subject-Specific Classifier | Calibrated online decoder with decision threshold |
| **3.3** | Closed-Loop VR Integration | Decoded brain state controls a VR cursor or avatar action |
| **3.4** | System Evaluation | Online accuracy, latency, usability, and failure-mode analysis |
| **3.5** | Final Portfolio Package | Technical report, demo video, poster, and tagged GitHub release |

**Final Gate:** Closed-loop prototype meets reliability threshold (≥70% over 20 discrete trials or statistically above chance); reproducible from README.

---

## Final Deliverables
- 3 GitHub repositories with clean code and documentation
- 3 demo videos
- 1 final technical report and presentation/poster
- Anonymized dataset, preprocessing scripts, and release package

## Tech Stack
- **Signal & ML:** Python, NumPy, SciPy, MNE-Python, scikit-learn
- **Real-Time & VR:** BrainFlow, Lab Streaming Layer (LSL), Unity (C#)
- **Hardware:** Consumer EEG headset (Muse 2/S or OpenBCI Ganglion)

## Data & Ethics
Educational prototype only—no diagnostic or medical claims. Personal EEG data is anonymized and collected with consent. All public datasets and open-source tools are cited.