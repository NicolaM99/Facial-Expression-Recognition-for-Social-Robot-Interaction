![Facial Expression Recognition — Computer vision evaluation for social robotics](docs/assets/cover.png)

# Facial Expression Recognition for Social Robot Interaction

Undergraduate Computer Science thesis archive investigating facial expression classification in unconstrained (*in-the-wild*) environments for human–robot interaction (HRI).

[Full BSc Thesis (PDF, Italian)](Tesi_Triennale_SISTEMI%20DI%20VISIONE.pdf)

---

## Overview

- **Institution:** University of Bari Aldo Moro — Department of Computer Science (BSc in Computer Science, Academic Year 2023–2024)
- **Author:** Nicola Mastromarino
- **Supervisor:** Prof. Berardina De Carolis
- **Co-supervisor:** Dr. Giuseppe Palestra

This thesis combines a structured literature review on facial expression recognition (FER) in social robotics with an empirical evaluation of the **Residual Masking Network (RMN)** on public facial expression datasets and a local REST microservice prototype documented in the thesis manuscript.

> **Construct validity note:** Discrete 7-class facial expression labels (`angry`, `disgust`, `fear`, `happy`, `neutral`, `sad`, `surprise`) represent visual classification categories learned from annotated image benchmarks; they do **not** directly measure or establish a person's internal emotional state.

---

## Research Scope & Methodology

1. **Systematic Literature Review (Chapter 1):** Structured around **PICO** and **SPIDER** frameworks across 10 research questions (`RQ1`–`RQ10`), analyzing environmental degradation factors (illumination, head pose, occlusion), demographic and dataset bias, hardware constraints on social robots, and privacy/ethical considerations.
2. **Deep Learning Architecture (Chapter 2):** Focuses on **Residual Masking Network (RMN)** (Pham et al., ICPR 2020), which pairs deep residual blocks with spatial masking modules to weight salient facial regions under unconstrained pose and lighting variations.
3. **Datasets Analyzed:**
   - **FER2013:** `35,887` grayscale `48×48` images (benchmark reference).
   - **VEMO:** `36,470` multi-resolution images (benchmark reference).
   - **AffectNet:** Large-scale *in-the-wild* facial expression dataset used for the author's local evaluation run.

---

## Verified Distinction: Literature Benchmarks vs. Author Experiments

A direct audit of [`Tesi_Triennale_SISTEMI DI VISIONE.pdf`](Tesi_Triennale_SISTEMI%20DI%20VISIONE.pdf) establishes the exact provenance of each reported result:

### 1. Cited Literature Benchmarks (Pham et al., ICPR 2020)

Reported in Thesis Tables 2.1 and 2.2 (p. 54) from published literature rather than author-trained runs:

- **FER2013 (Literature `[33]`):** `ResMaskingNet` achieves **`74.14%`** accuracy (`76.82%` in the `ResMaskingNet + 6CNN` ensemble), compared against cited baselines (`VGG19` `70.80%`, `ResNet34` `72.42%`, `CBAM_ResNet50` `73.39%`).
- **VEMO (Literature `[31]`):** Cited comparison of baseline models reproduced by Pham et al. on VEMO (`ResAttNet56` `60.82%`, `ResNet18` `63.94%`, `ResNet34` `64.84%`, `ResMaskingNet` **`65.95%`** / `65.949%`).

### 2. Author-Executed Evaluation on AffectNet (Thesis Section 2.5, pp. 55–62)

Executed locally by the author in Python (`3.12.6`, `PyTorch`, `OpenCV`, pretrained `rmn` package with `224×224` resizing and YUV Y-channel histogram equalization) across the 7 canonical AffectNet classes (Thesis Table 2.4 & Confusion Matrix Figure 2.1):

| Evaluation Metric | Recorded Value |
| :--- | ---: |
| **Accuracy** | **0.572** (`57.2%`) |
| **Weighted Precision** | **0.596** |
| **Weighted Recall** | **0.572** |
| **Cohen's $\kappa$** | **0.501** |
| **Weighted F1-Score** | **0.571** |

### 3. Prototypes Documented in the Thesis vs. Future Work

- **Documented Software Prototypes (Thesis Section 2.6, pp. 63–73):** The PDF manuscript includes Python listings for live OpenCV webcam inference, frame-sampled MP4 video analysis with JSON probability logging, and a local **Flask REST microservice** (`POST /analizza_emozione` on `localhost:5000`, returning detected face bounding boxes and 7-class probability distributions) paired with a `requests` test client.
- **Repository Archive Contents:** This GitHub repository serves as the **thesis document archive** (containing the full PDF manuscript and documentation); standalone `.py` source files, model weights, and benchmark datasets are not committed to the repository tree.
- **Future Work:** Physical deployment and latency benchmarking on onboard social robot hardware (e.g., NAO or Pepper), cross-dataset bias mitigation, and domain adaptation remain proposed future directions rather than completed deployments.

---

## References & Copyright Note

- Pham, L., Vu, T. H., & Tran, T. A. (2020). *Facial Expression Recognition using Residual Masking Network*. IEEE 25th International Conference on Pattern Recognition (ICPR), pp. 4513–4519.
- Mollahosseini, A., Hasani, B., & Mahoor, M. H. (2019). *AffectNet: A Database for Facial Expression, Valence, and Arousal Computing in the Wild*. IEEE Transactions on Affective Computing.

Academic thesis archive — University of Bari Aldo Moro (2024). No separate open-source software `LICENSE` file is bundled in this archive.
