# Fashion MNIST Classification Using ANN and CNN

## Project Overview
This project uses the Fashion MNIST dataset to classify images of clothing, footwear, and accessories. Two deep learning models are implemented:

- **Artificial Neural Network (ANN)**
- **Convolutional Neural Network (CNN)**

The project compares the performance of ANN and CNN in terms of accuracy, loss, confusion matrix, and computational time.

## Dataset
The Fashion MNIST dataset consists of 70,000 grayscale images of size 28x28 pixels. Each image belongs to one of 10 fashion categories, including T-shirts, trousers, dresses, shoes, etc. The dataset is loaded directly from the Keras API.

## Objectives
- Build and train an ANN model for image classification.
- Build and train a CNN model for image classification.
- Compare models based on:
  - Training, validation, and test loss
  - Training, validation, and test accuracy
  - Confusion matrix
  - Computational time
- Apply techniques to reduce overfitting (e.g., data augmentation, regularization, early stopping).

## Tools and Libraries
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methodology
1. Load Fashion MNIST dataset from Keras.
2. Preprocess images and labels.
3. Build ANN and CNN models.
4. Train models and evaluate performance on validation and test sets.
5. Compare results:
   - CNN generally achieves higher accuracy and better feature learning than ANN.
   - ANN is faster in training but slightly less accurate.
6. Apply techniques to reduce overfitting and improve generalization.

## Results
- ANN achieved high accuracy (~90%) on the training set with minimal overfitting.
- CNN outperformed ANN in overall accuracy and feature representation.
- Computational time was higher for CNN due to convolutional layers.
- Confusion matrix analysis shows CNN has better class-wise predictions.
- Overfitting was mitigated using data augmentation, regularization, and early stopping.
