# Handwritten Digit Recognition using CNN

## Name: Mai Ragab

## Problem Description
This project implements a Convolutional Neural Network (CNN) for handwritten digit recognition using the MNIST dataset.
The model classifies grayscale images of handwritten digits (0–9).

## Dataset
The MNIST dataset is used, which contains 28x28 grayscale images of handwritten digits.

Dataset is loaded using:
torchvision.datasets.MNIST

## Data Preprocessing
The following preprocessing steps were applied:
- Conversion to Tensor
- Normalization (mean=0.5, std=0.5)
- Train/Validation/Test split (80% training, 20% validation)

## Model Architecture
Two CNN models were implemented:

### Model 1: CNN with Adam Optimizer
- Conv2D (32 filters)
- ReLU Activation
- Batch Normalization
- MaxPooling
- Conv2D (64 filters)
- ReLU Activation
- Batch Normalization
- MaxPooling
- Fully Connected Layer (128 neurons)
- Dropout (0.5)
- Output Layer (10 classes)

### Model 2: CNN with SGD Optimizer
Same architecture as Model 1 but trained using SGD optimizer.

## Training Details
- Loss Function: CrossEntropyLoss
- Optimizers:
  - Adam (lr = 0.001)
  - SGD (lr = 0.01)
- Epochs: 10
- Batch Size: 64

Training and validation accuracy/loss were monitored for each epoch.

## Evaluation

### Results

| Model | Accuracy | Loss |
|------|----------|------|
| CNN + Adam | 99.19% | 0.033103 |
| CNN + SGD | 99.15% | 0.025986 |

## Visualization
The following plots were generated:
- Training vs Validation Loss
- Training vs Validation Accuracy

(Implemented using dual-axis plot in matplotlib)

## Key Features
- CNN-based image classification
- Batch Normalization
- Dropout regularization
- Comparison between Adam and SGD optimizers
- Train/Validation/Test split
- Performance monitoring during training

## How to Run

```bash
pip install torch torchvision matplotlib


Notes

* This project was implemented as part of a Deep Learning course requirement.
* The goal is to compare optimizer performance (Adam vs SGD) on MNIST classification.



