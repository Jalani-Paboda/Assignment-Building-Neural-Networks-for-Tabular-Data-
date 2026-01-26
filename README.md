# Neural Network for Tabular Data (PyTorch)

A machine learning project that implements a feedforward neural network
to classify structured (tabular) data using PyTorch.

## Overview
This project uses the Wine dataset from scikit-learn to demonstrate an
end-to-end neural network workflow, including data preprocessing,
model training, validation, and evaluation.

## Dataset
- Wine dataset (scikit-learn)
- 13 numerical features
- 3 target classes

## Model Architecture
- Fully connected neural network
- Input layer → Hidden layer (16 units, ReLU) → Output layer
- Loss function: CrossEntropyLoss
- Optimizer: Adam

## Workflow
- Data standardization using StandardScaler
- Stratified train / validation / test split (60 / 20 / 20)
- Model training with validation monitoring
- Performance evaluation using:
  - Accuracy
  - Classification report
  - Confusion matrix
- Visualization of training/validation loss and accuracy

## Results
- Test accuracy: ~97%
- Stable convergence with minimal overfitting

## Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- PyTorch
- Matplotlib

## Purpose
This project was created to practice applying neural networks to tabular
data and to gain hands-on experience with PyTorch and model evaluation.

## Status
Completed
