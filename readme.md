# Independent Neurotechnology & VR Engineering Portfolio
## From Offline EEG Decoding to a Closed-Loop BCI–VR Prototype

### Overview
This 24-week independent engineering project documents the end-to-end development of a Brain–Computer Interface (BCI) and Virtual Reality (VR) system. Starting with public neurophysiological datasets and progressing to a consumer EEG headset, the project bridges **digital signal processing, machine learning, and real-time 3D interaction** to decode human brain activity and control a VR environment in a closed loop.

The work prioritizes reproducible pipelines, honest empirical evaluation, and documented limitations—demonstrating applied mathematics and systems integration without requiring laboratory-grade equipment.

---

## Core Engineering Principles

- **Offline to Real-Time Progression:** Establish statistically validated decoding pipelines on public datasets before transitioning to live hardware streaming and low-latency VR control.
- **Just-in-Time Theory:** Apply linear algebra, probability, spectral analysis, and spatial filtering directly to working pipelines.
- **Empirical Gating:** Select the final BCI paradigm (motor imagery, SSVEP, or blink/attention control) based on measured online reliability rather than assumption.
- **Honest Documentation:** Report accuracy, latency, calibration procedures, and failure modes transparently.

---

## System Architecture & Milestones

### Milestone 1 — Offline EEG Decoding Foundation *(Weeks 1–8)*
**Objective:** Build a reproducible EEG signal-processing and classification pipeline on public data, paired with a baseline VR environment.
- **EEG Signal Processing:** Load public PhysioNet recordings, compute power spectral density (PSD), separate alpha/beta bands, and inspect/remove eye-blink artifacts.
- **Motor Imagery Classifier:** Implement Common Spatial Patterns (CSP) with Linear Discriminant Analysis (LDA) using MNE-Python and scikit-learn; validate via cross-validation and held-out trials.
- **Unity Baseline Scene:** Build a scripted 3D room with keyboard navigation as the integration target for live BCI input.
- **Stretch Goal:** Implement CSP from scratch in NumPy and verify numerically against MNE.
- **Acceptance Criteria:** End-to-end pipeline runs from raw data to classification; above-chance accuracy on held-out trials for one subject/two classes; reproducible from README.

### Milestone 2 — Real-Time BCI → VR Bridge *(Weeks 9–16)*
**Objective:** Stream live EEG from a consumer headset and drive a VR object in real time.
- **Live Acquisition:** Stream from Muse or OpenBCI via LSL/BrainFlow; maintain stable recording and logging.
- **Real-Time State Index:** Compute sliding-window band power to calibrate and smooth "rest" vs. "focus" states.
- **BCI → Unity Integration:** Transmit decoded state metrics to Unity to modulate object size, speed, or brightness at ≥1 Hz.
- **Latency Characterization:** Measure and report end-to-end acquisition-to-render latency.
- **Stretch Goals:** Full latency breakdown (acquisition, processing, communication, rendering) and a binary blink detector.
- **Acceptance Criteria:** Stable ≥5-minute live stream; visible VR response to decoded state; documented calibration and latency estimates.

### Milestone 3 — Closed-Loop BCI → VR Prototype *(Weeks 17–24)*
**Objective:** Collect subject-specific EEG data and demonstrate a closed-loop VR interaction evaluated against pre-defined reliability thresholds.
- **Paradigm Selection Gate (Week 17):** Select the control paradigm based on measured signal quality:
  - *Motor Imagery* if online held-out accuracy ≥60%.
  - *SSVEP* if frequency tagging yields a clearer response.
  - *Blink/Attention Control* as a reliable fallback.
- **Subject-Specific Classifier:** Design visual-cue trials, collect personal EEG data, extract features, and calibrate an online decision rule.
- **Closed-Loop VR Action:** Map decoded intent to cursor movement or avatar actions in Unity.
- **Evaluation & Release:** Quantify online accuracy (target ≥70% over 20 trials or statistically above chance), response latency, usability, and failure modes.
- **Acceptance Criteria:** Working closed-loop prototype, anonymized dataset/preprocessing scripts, technical report, and reproducible GitHub release.

---

## Final Deliverables

| Deliverable | Description |
| :--- | :--- |
| **Offline Decoding Pipeline** | Reproducible EEG spectral/CSP classification notebooks on public datasets. |
| **Real-Time BCI–VR Bridge** | Live EEG stream mapped to Unity parameters with measured latency. |
| **Closed-Loop Prototype** | Subject-specific decoder controlling a VR action with empirical evaluation. |
| **Public Portfolio** | 3 GitHub repositories, 3 demo videos, 1 final technical report, and a presentation/poster. |
| **Technical Reflection** | Documented limitations, ethics, and proposed next steps. |

---

## Technical Stack & References

- **Signal Processing & ML:** Python, NumPy, SciPy, MNE-Python, scikit-learn, BrainFlow, Lab Streaming Layer (LSL).
- **VR & Real-Time Interaction:** Unity (C#), socket/LSL networking.
- **Hardware:** Consumer EEG headset (Muse 2/S or OpenBCI Ganglion), offline first.
- **Core Theory:**
  - Linear algebra & signal processing: 3Blue1Brown, MIT 18.065.
  - Probability: MIT 6.041.
  - BCI & EEG fundamentals: NeuroTechX Primer, MNE tutorials, Rao (*Brain–Computer Interfacing*).

---

## Ethics, Safety & Data Governance

- **Educational Prototype Only:** This project does not make medical claims or perform diagnosis.
- **Consent & Privacy:** Personal EEG data is anonymized prior to analysis or release; raw personal recordings are not published without consent.
- **Hardware Safety:** Follow manufacturer safety instructions and stop sessions if discomfort occurs.
- **Attribution:** All public datasets and open-source tools are cited.