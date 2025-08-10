# Kidney Stone Detection Project

A deep learning project for classifying and detecting kidney stones in ultrasound images using PyTorch and YOLO.

## Project Overview
- **Objective**: Build deep learning models for:
  1. Classifying ultrasound images as Normal or Stone.
  2. Detecting kidney stones with bounding boxes using object detection.
- **Dataset**: 9,416 ultrasound images (4,414 Normal, 5,002 Stone) from Kaggle, resized to 512x512, collected from multiple hospitals (CC BY 4.0 license).
- **Status**: Dataset split into train (3,531 Normal, 4,001 Stone), valid (441 Normal, 501 Stone), and test (442 Normal, 500 Stone).

## Environment Setup
- **Python**: 3.11.9 with `venv`
- **Hardware**: NVIDIA GeForce RTX 3050 Laptop GPU
- **PyTorch**: 2.5.1 with CUDA 12.1 (compatible with CUDA 13.0)
- **Libraries**: `ultralytics`, `opencv-python`, `albumentations`, `scikit-learn`, `matplotlib`, `pandas`, `kaggle`
- **Development**: Jupyter Notebook
- **Troubleshooting**:
  - Resolved PyTorch hash mismatch by downloading wheel files offline.
  - Fixed Kaggle API `KeyError: 'username'` by configuring `kaggle.json`.
  - Handled `unzip` unavailability by manually extracting dataset.
  - Addressed `IncompleteRead` error by manually downloading dataset.
  - Fixed `ValueError: n_samples=0` in dataset split by adding `.JPG` extension support.

## Dataset
- Downloaded manually from [Kaggle](https://www.kaggle.com/datasets/imtkaggleteam/kidney-stone-classification-and-object-detection)
- Structure: `data/Normal`, `data/Stone`, split into `train`, `valid`, `test`
- Exploration: Visualized samples, confirmed counts
- Split: Train (3,531 Normal, 4,001 Stone), Valid (441 Normal, 501 Stone), Test (442 Normal, 500 Stone)

## Installation
```bash
python -m venv kidney_stone
kidney_stone\Scripts\activate
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install ultralytics opencv-python numpy pandas matplotlib scikit-learn albumentations kaggle jupyter ipykernel
python -m ipykernel install --user --name kidney_stone --display-name "Kidney Stone Env"
# Dataset manually downloaded and extracted