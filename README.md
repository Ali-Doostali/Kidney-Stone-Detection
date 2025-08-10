<<<<<<< HEAD

Kidney Stone Detection Project
A deep learning project for classifying and detecting kidney stones in ultrasound images using PyTorch and YOLO.

Project Overview
Objective: Build deep learning models for:

Classifying ultrasound images as Normal or Stone.

Detecting kidney stones with bounding boxes using object detection.

Dataset: 9,416 ultrasound images (4,414 Normal, 5,002 Stone) from Kaggle, resized to 512x512, collected from multiple hospitals (CC BY 4.0 license).

Status: Completed Step 1 (classification) with EfficientNet-B0 and ResNet18.

Environment Setup
Python: 3.11.9 with venv

Hardware: NVIDIA GeForce RTX 3050 Laptop GPU

PyTorch: 2.5.1 with CUDA 12.1 (compatible with CUDA 13.0)

Libraries: ultralytics, opencv-python, albumentations, scikit-learn, matplotlib, pandas, kaggle

Development: Jupyter Notebook

Troubleshooting:

Resolved PyTorch hash mismatch by downloading wheel files offline.

Fixed Kaggle API KeyError: 'username' by configuring kaggle.json.

Handled unzip unavailability by manually extracting dataset.

Addressed IncompleteRead error by manually downloading dataset.

Fixed ValueError: n_samples=0 in dataset split by adding .JPG extension support.

Dataset
Downloaded manually from Kaggle

Structure: data/Normal, data/Stone, split into train, valid, test

Split: Train (3,531 Normal, 4,001 Stone), Valid (441 Normal, 501 Stone), Test (442 Normal, 500 Stone)

Installation
python -m venv kidney_stone
kidney_stone\Scripts\activate
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install ultralytics opencv-python numpy pandas matplotlib scikit-learn albumentations kaggle jupyter ipykernel
python -m ipykernel install --user --name kidney_stone --display-name "Kidney Stone Env"
# Dataset manually downloaded and extracted
Steps
Step 1: Dataset Preparation and Classification
Exploration and Splitting: Visualized sample images, confirmed counts, and split dataset into train (80%), validation (10%), and test (10%) using stratified sampling.

Classification:

EfficientNet-B0:

Validation Accuracy: 100.00%

Validation Precision: 100.00%

Validation Recall: 100.00%

Test Accuracy: 100.00%

Test Precision: 100.00%

Test Recall: 100.00%

Validation Confusion Matrix: [[441, 0], [0, 501]]

Test Confusion Matrix: [[442, 0], [0, 500]]

ResNet18:

Validation Accuracy: 100.00%

Validation Precision: 100.00%

Validation Recall: 100.00%

Test Accuracy: 99.89%

Test Precision: 99.80%

Test Recall: 100.00%

Validation Confusion Matrix: [[441, 0], [0, 501]]

Test Confusion Matrix: [[441, 1], [0, 500]]

Notebook: notebooks/classification.ipynb (includes exploration, splitting, and classification)

Outputs:

Dataset Samples

EfficientNet Loss and Accuracy

EfficientNet Validation Confusion Matrix

EfficientNet Test Confusion Matrix

ResNet18 Loss and Accuracy

ResNet18 Validation Confusion Matrix

ResNet18 Test Confusion Matrix


Step 2: Object Detection with YOLOv8
Status: In progress

Plan: Label bounding boxes for Stone images using Roboflow, train YOLOv8 model.

Next Steps
Complete Step 2: Object detection with YOLOv8
=======
# Kidney-Stone-Detection
Deep learning project for kidney stone classification and detection
>>>>>>> 766f6c275f4ee59e68394383bf7f1e949647f524
