# Adaptive-Tactical-AI-for-Concrete-Crack-Detection

## Overview

This project presents an AI-based framework for automated concrete crack detection using Transfer Learning and Context-Aware Feature Extraction techniques.

The work has been accepted as a book chapter in a Wiley publication and focuses on improving structural health monitoring through deep learning and machine learning approaches.

> Publication Status: Accepted for publication as a Wiley book chapter. Full manuscript, trained models, and implementation details are not publicly released until publication.

---

## Problem Statement

Concrete cracks are one of the earliest indicators of structural deterioration in buildings, bridges, roads, and other civil infrastructure.

Traditional inspection methods are:

- Time-consuming
- Labor-intensive
- Subject to human error
- Difficult to scale

This project explores AI-driven crack detection to improve inspection accuracy and automation.

---

## Objectives

- Detect concrete surface cracks automatically from images
- Compare multiple Transfer Learning architectures
- Evaluate traditional Machine Learning approaches using handcrafted features
- Identify the most effective architecture for crack detection
- Improve infrastructure inspection through intelligent automation

---

## Dataset

The study utilized a publicly available concrete crack image dataset containing:

- 40,000 Images
- 20,000 Crack Images
- 20,000 Non-Crack Images
- Balanced Binary Classification Problem

Dataset Source:

https://www.kaggle.com/datasets/arunrk7/surface-crack-detection

---

## Methodology

### Deep Learning Pipeline

1. Data Collection
2. Data Splitting
3. Image Preprocessing
4. Transfer Learning
5. Model Evaluation
6. Crack Classification

### Traditional Machine Learning Pipeline

1. Feature Extraction
2. Feature Engineering
3. Model Training
4. Performance Evaluation

---

## Feature Extraction Techniques

### Statistical Features

- Mean
- Standard Deviation
- Variance
- Entropy
- Skewness
- Kurtosis

### Texture Features

- GLCM Features
- Local Binary Patterns (LBP)
- Gabor Filters

### Shape Features

- Hu Moments
- Contour Analysis

### Edge Features

- Sobel Features
- Canny Edge Features
- Histogram of Oriented Gradients (HOG)

### Color Features

- Hue Statistics
- Saturation Statistics
- Value Statistics

---

## Transfer Learning Models Evaluated

- VGG16
- ResNet50
- DenseNet121
- InceptionV3
- Xception
- NASNetMobile
- MobileNetV2
- EfficientNetB0

---

## Traditional Machine Learning Models Evaluated

- Random Forest
- Decision Tree
- Support Vector Machine
- K-Nearest Neighbors
- Logistic Regression

---

## Deep Learning Models Evaluated

- Artificial Neural Network (ANN)
- 1D Convolutional Neural Network (CNN)

---

## Proposed Architecture

The proposed approach utilizes:

- Transfer Learning
- Xception Architecture
- Context-Aware Feature Extraction
- Hybrid Evaluation Strategy

The Xception model was selected due to its efficient Depthwise Separable Convolution mechanism and superior performance.

---

## Results

### Best Deep Learning Model

| Model | Test Accuracy |
|---------|------------|
| Xception | 99.80% |

### Best Machine Learning Model

| Model | Test Accuracy |
|---------|------------|
| Random Forest | 99.80% |

### Key Findings

- Xception achieved the highest performance among all transfer learning models.
- Random Forest achieved the highest accuracy among traditional machine learning methods.
- Deep learning models showed stronger feature learning capabilities.
- Feature engineering significantly improved classical machine learning performance.

---

## Technologies Used

- Python
- TensorFlow
- Keras
- Scikit-Learn
- OpenCV
- NumPy
- Pandas
- Matplotlib

---

## Applications

- Structural Health Monitoring
- Smart Infrastructure
- Bridge Inspection
- Road Surface Monitoring
- Building Maintenance
- Predictive Maintenance

---

## Future Work

- Real-time crack detection systems
- Drone-based infrastructure inspection
- Edge AI deployment
- Explainable AI integration
- Multi-class crack severity classification

---
## Authors

### R. Sakthi Aakarshan
M.Sc Data Science  
SASTRA Deemed University, Thanjavur, Tamil Nadu, India

### Dr. B. Santhi
Dean, Srinivasa Ramanujan Centre (SRC)  
SASTRA Deemed University, Kumbakonam, Tamil Nadu, India

---

## Contact

📧 Email: sakthiaakarshan@gmail.com

---

## Acknowledgement

The authors would like to thank SASTRA Deemed University for providing the academic environment and support for this research work.
---

## Citation

If you use this work, please cite the forthcoming Wiley book chapter after publication.

---

## License

This repository is intended for research and academic showcase purposes only.