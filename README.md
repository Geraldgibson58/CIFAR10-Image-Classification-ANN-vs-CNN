# CIFAR-10 Image Classification: ANN vs. CNN

## Project Overview

This project explores the application of Artificial Neural Networks (ANN) and Convolutional Neural Networks (CNN) for image classification using the CIFAR-10 dataset. The primary objective is to evaluate and compare both deep learning architectures to determine their effectiveness in recognizing and classifying images across 10 distinct categories.

## Project Objectives

- Explore and preprocess image classification data.
- Develop and train a fully connected ANN.
- Develop and train a CNN for spatial feature extraction.
- Generate predictions using both neural networks.
- Evaluate model accuracy and classification performance.
- Examine the advantages of convolutional architectures for computer vision.

## Dataset

The CIFAR-10 dataset is obtained from the Keras datasets library and contains 60,000 RGB images with dimensions of 32 × 32 pixels.

### Image Categories

| Class ID | Category |
|---|---|
| 0 | Airplane |
| 1 | Automobile |
| 2 | Bird |
| 3 | Cat |
| 4 | Deer |
| 5 | Dog |
| 6 | Frog |
| 7 | Horse |
| 8 | Ship |
| 9 | Truck |

### Data Distribution

| Dataset | Images | Percentage |
|---|---:|---:|
| Training | 45,000 | 75% |
| Validation | 5,000 | 8.33% |
| Testing | 10,000 | 16.67% |
| **Total** | **60,000** | **100%** |

## Methodology

### 1. Exploratory Data Analysis (EDA)

- Dataset structure and image dimensions.
- Class distribution analysis.
- Visualization of 100 sample images across all 10 categories.
- Pixel normalization and stratified data partitioning.

### 2. Artificial Neural Network (ANN)

- Flatten input layer.
- Fully connected dense layers.
- ReLU activation functions.
- Dropout regularization.
- Softmax output layer.
- Adam optimization.

### 3. Convolutional Neural Network (CNN)

- Three convolutional blocks with 32, 64, and 128 filters.
- Max-pooling layers.
- Spatial feature extraction.
- Dropout regularization.
- Fully connected classification layer.
- Softmax output layer.
- Adam optimization.

Both models use a maximum of 15 training epochs, a batch size of 128, and early stopping to control overfitting.

## Model Evaluation

Model performance is evaluated using:

- Classification accuracy
- Cross-entropy loss
- Precision
- Recall
- F1-score
- Confusion matrices
- Training and validation learning curves
- Per-class classification accuracy
- Prediction confidence scores

## Technologies and Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Key Concepts

Deep Learning | Computer Vision | Image Classification | Neural Networks | Feature Extraction | Predictive Modeling | Model Evaluation | Exploratory Data Analysis

## Results and Conclusion

This project investigates the performance differences between traditional fully connected neural networks and convolutional neural networks. Unlike an ANN, a CNN preserves spatial relationships between pixels and learns hierarchical image features, making it particularly suitable for image classification.

The notebook automatically generates performance comparisons, visualizations, and a data-driven conclusion based on the actual training and testing results.

## How to Run

1. Download or clone this repository.
2. Open the Jupyter Notebook using Jupyter or Google Colab.
3. Install the required Python libraries.
4. Execute all notebook cells.
5. Review the generated predictions, visualizations, and model performance comparisons.

A GPU-enabled environment is recommended for model training.

## References

- [CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html)
- [Keras CIFAR-10 Documentation](https://keras.io/api/datasets/cifar10/)
- [Keras Convolutional Layers](https://keras.io/api/layers/convolution_layers/convolution2d/)

## Academic Information

**Program:** Master of Data Science

**Course:** ANA 675

**Institution:** National University

**Project:** Deep Learning and Image Classification
