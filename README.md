# Robust Subject-Invariant EEG Sleep Staging via Domain Adversarial Deep Learning

**Author:** Vibhansh Goel (`P26AI0010`, `p26ai0010@iitj.ac.in`)  
**Institution:** Indian Institute of Technology Jodhpur

## Overview
Automated sleep staging from EEG/PSG signals often degrades on unseen patients due to inter-subject distribution shift (skull conductivity, electrode impedance, and baseline spectral differences). This repository implements a subject-invariant deep learning pipeline combining:
1. **1D-CNN + Temporal Self-Attention** with learnable attention pooling to capture intra-epoch sleep microstructures (sleep spindles, K-complexes, REM bursts).
2. **Class-Conditional Domain Adversarial Neural Network (CDAN)** with a Gradient Reversal Layer (GRL) to align subject distributions per sleep stage (`W`, `N1`, `N2`, `N3`, `REM`).
3. **Supervised Contrastive (SupCon) Regularization** to pull same-stage epochs from different subjects closer in latent space.

## Repository Structure
```text
.
├── README.md
├── REPRODUCIBILITY.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md                   # Data access & unpublished dataset statement
├── notebooks/
│   └── sleep_staging_colab.ipynb   # End-to-end preprocessing, training & evaluation
├── checkpoints/
│   ├── best_sleep_cnn.pt           # Baseline 1D-CNN weights
│   └── best_dann_sleepnet.pt       # Proposed DANN + Attention + SupCon weights
└── results/
    └── ...                         # Confusion matrices, classification reports & plots