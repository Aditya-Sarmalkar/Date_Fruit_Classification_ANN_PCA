# Date Fruit Classification using ANN and PCA

## Project Overview
This project explores date fruit classification using an Artificial Neural Network (ANN) built with PyTorch.

Two experiments were conducted:
1. ANN classification using the original dataset features.
2. ANN classification using PCA-transformed features to investigate the impact of dimensionality reduction on classification performance.

## Experiments

### 1. Original ANN
- Framework: PyTorch
- Architecture: 2 hidden layers (64 neurons each)
- Activation function: ReLU
- Loss function: CrossEntropyLoss
- Optimizer: Adam
- Epochs: 100

**Test Accuracy: 93.888%**

### 2. PCA + ANN
- Dimensionality reduction: Principal Component Analysis (PCA)
- Number of principal components: 2
- Explained variance retained: 63.98%
- ANN architecture: Same hidden-layer architecture as the original model
- Framework: PyTorch

**Test Accuracy: 85.556%**

## Results Comparison

| Model | Test Accuracy |
|---|---:|
| Original ANN | 93.888% |
| PCA + ANN | 85.556% |

## Conclusion

The PCA experiment reduced the input dimensionality to two principal components while retaining approximately 63.98% of the original variance.

However, the PCA-based ANN achieved lower classification accuracy than the original ANN.

This experiment demonstrates that dimensionality reduction does not necessarily improve classification performance, as some information useful for distinguishing classes may be lost.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- PyTorch
- Matplotlib
- Jupyter Notebook
