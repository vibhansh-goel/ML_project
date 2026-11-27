# Reproducibility Artifacts & Declaration Statement

## Declaration of Reproducibility
I declare that all experimental results, metrics, and figures reported in the accompanying CVPR-format report and presentation were generated directly from the codebase and checkpoints archived in this repository. All random seeds, model architectures, loss weights, and training hyperparameters are explicitly fixed in the notebook.

## Environment & Hardware Specifications
- **Platform:** Google Colab (NVIDIA T4 GPU, 16 GB VRAM)
- **Language & Framework:** Python 3, PyTorch (CUDA-enabled)
- **Dependencies:** Pinned in `requirements.txt`
- **Random Seed:** `SEED = 42` (`torch.manual_seed(42)`, `np.random.seed(42)`)

## Key Hyperparameters
- **Optimizer:** `AdamW` (`lr=1e-3`, `weight_decay=1e-3`)
- **Scheduler:** `ReduceLROnPlateau` (`mode="max"`, `factor=0.5`, `patience=4` monitored on validation Macro-F1)
- **Batch Size:** `64`
- **Epochs:** `50`
- **Class Imbalance Handling:** Softened inverse square-root class weights on `CrossEntropyLoss`
- **Adversarial & Contrastive Weights:** `LAMBDA_DOM = 0.2`, `LAMBDA_SUPCON = 0.1`, `temperature = 0.07`
- **Gradient Clipping:** `max_norm = 2.0`

## Model Checkpoints
- `checkpoints/best_sleep_cnn.pt` — Best validation Macro-F1 checkpoint for the baseline 1D-CNN.
- `checkpoints/best_dann_sleepnet.pt` — Best validation Macro-F1 checkpoint for the proposed `SubjectInvariantSleepNet` (1D-CNN + Temporal Self-Attention + Class-Conditional DANN + SupCon).

## Dataset Availability Note
The multi-channel Polysomnography (PSG) dataset used in this study is **unpublished private laboratory data** restricted under institutional ethics approval and cannot be publicly redistributed. Accordingly, no raw or preprocessed data files are stored in this repository. The complete preprocessing pipeline (0.3–30 Hz bandpass filtering, 30-second epoching at 100 Hz, and epoch-wise z-score normalization) and trained model weights are provided so the workflow can be reproduced on any compatible 5-stage (`W`, `N1`, `N2`, `N3`, `REM`) PSG dataset such as Sleep-EDF.

## Commit History (Hashes & Timestamps)
- \c2e6161\ | 2026-11-27 06:11:38 +0530 | docs: add reproducibility declaration
- \722f884\ | 2026-11-27 06:10:57 +0530 | feat: add trained model checkpoints
- \c031cc4\ | 2026-11-27 06:10:04 +0530 | feat: add Colab notebook with preprocessing, baseline, and DANN+SupCon model
- \07ba8b0\ | 2026-11-27 06:09:14 +0530 | chore: initialize repository with README and requirements

- `<commit