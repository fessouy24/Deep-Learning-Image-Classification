# Retinal Disease Classification

```
Deep Learning Project Documentation
```
```
PyTorch 2.5.1 RTX 4060 Retinal OCT-C
```
This project implements a high-performance deep learning pipeline to classify 8
types of retinal diseases from Optical Coherence Tomography (OCT) images. The
architecture explores a range of models, from lightweight variants to custom
attention-based residual networks.

## 📊 Dataset Overview

The project utilizes the **Retinal OCT-C8** dataset, consisting of 24,000 high-resolution
images categorized into 8 distinct classes:

```
Class Label Description
```
```
AMD Age-related Macular Degeneration
```
```
CNV Choroidal Neovascularization
```
```
DME Diabetic Macular Edema
```
```
DR Diabetic Retinopathy
```
```
NORMAL Healthy Retinal Scans
```
```
And 3 more... CSR, DRUSEN, MH
```

## 🧠 Architectures Evaluated

```
VGG-11 (BN): Robust backbone with Batch Normalization and ImageNet
weights.
ShuffleNetV2: Lightweight, mobile-optimized architecture using channel
shuffling.
SE-ResNet-50: A ResNet-50 backbone modified with Squeeze-and-Excitation
(SE) blocks for dynamic channel-wise feature recalibration.
```
## 💻 System & Environment

Optimized for NVIDIA hardware with the following specifications:

```
GPU: NVIDIA GeForce RTX 4060 (8GB VRAM)
CUDA: 12.
Framework: PyTorch 2.5.1 / Torchvision 0.20.
```
## 🚀 Quick Start Guide

### 1. Install Dependencies

```
pip install torch torchvision timm matplotlib seaborn scikit-learn
```
### 2. Setup Dataset

Ensure the DATA_ROOT path in the notebook points to your
local /RetinalOCT_Dataset directory, containing /train , /val , and /test
subfolders.

```
Author: Youssef Haitham | ID: 233579 | Group: 15
```
#### • • • • • •


