# Noise Effects on CNN, Transformer, and MambaOut Architectures in Brain MRI Classification

[![Open In Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/kernels/welcome?src=https://github.com/YOUR-USERNAME/YOUR-REPO/blob/main/MambaOut_Tiny_Brain_Tumor_Noise_Robustness.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/MambaOut_Tiny_Brain_Tumor_Noise_Robustness.ipynb)

Official code for the paper (under preparation):
**"Noise Effects on CNN, Transformer, and MambaOut Architectures in Brain MRI Classification"**

This repository evaluates how Gaussian and Rician noise affect four ImageNet-pretrained
architectures fine-tuned for 4-class brain tumor MRI classification:

| Family       | Model          |
|--------------|----------------|
| CNN          | ResNet-50      |
| CNN          | DenseNet-121   |
| Transformer  | Swin-T         |
| MambaOut     | MambaOut-Tiny  |

## Dataset

**BDNeuro-MRI: A Bangladeshi Clinical Brain Tumor MRI Dataset**
Original source (Mendeley Data): https://data.mendeley.com/datasets/zwr4ntf94j/7

Classes: `glioma`, `meningioma`, `notumor`, `pituitary`.
The dataset is **not** included in this repository. Please follow the dataset license
and cite the original authors.

Expected folder structure:

```
Brain_Tumor_MRI_Dataset_Final/
├── train/  (glioma, meningioma, notumor, pituitary)
├── val/
└── test/
```

## Quick start on Kaggle (recommended)

1. Download the dataset from the Mendeley link above and unzip it.
2. On Kaggle: **Datasets → New Dataset**, upload the folder that contains `train/`, `val/`, `test/`, and create the dataset.
3. Create a new Notebook: **File → Import Notebook**, and upload the `.ipynb` file from this repo
   (or use the "Open in Kaggle" badge above).
4. In the notebook sidebar → **Add Input** → select your dataset.
5. In **Settings**:
   - Accelerator: **GPU (T4 / P100)**
   - Internet: **On** (needed to download pretrained weights)
6. Run the notebook. The dataset path is detected automatically (see the first cells).
   To switch models, change `MODEL_NAME` in `Config`:
   `resnet50`, `densenet121`, `swin`, `mambaout_tiny`.

## Local usage

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
pip install -r requirements.txt
jupyter notebook MambaOut_Tiny_Brain_Tumor_Noise_Robustness.ipynb
```
Then set the dataset paths in `Config`.

## Method summary

- Two-phase training: Phase 1 = classifier head only (5 epochs, frozen backbone);
  Phase 2 = full fine-tuning (30 epochs, AdamW, cosine annealing).
- Class-weighted cross-entropy with label smoothing 0.1; mixed precision (AMP).
- Augmentation: small rotation and affine only (no horizontal flip for MRI).
- Noise is injected on raw intensities in [0, 1] **before** ImageNet normalization:
  - Gaussian: `I + N(0, σ²)`
  - Rician: `sqrt((I + N1)² + N2²)`
  - σ ∈ {0.05, 0.10, 0.15, 0.20}
- Metrics: Accuracy, Macro-F1, Precision, Recall, Balanced Accuracy,
  Performance Drop (PD), Accuracy Retention (AR).
- Seed: 42.

