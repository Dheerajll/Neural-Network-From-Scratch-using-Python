
# MNIST Digit Classification – Neural Network from Scratch

A handwritten digit classification project that implements a fully connected neural network using **NumPy**, without relying on deep learning frameworks like TensorFlow or PyTorch.

## Overview

The project uses the MNIST dataset to classify handwritten digits (0–9) from 28×28 grayscale images.

The main goal was to understand the underlying mathematics and mechanics of neural networks by implementing forward propagation, backpropagation, activation functions, loss calculation, and the Adam optimizer from scratch.

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Model Architecture

The neural network consists of:

- **Input Layer:** 784 neurons (28×28 flattened image).
- **Hidden Layer 1:** 64 neurons with ReLU activation.
- **Hidden Layer 2:** 64 neurons with ReLU activation.
- **Output Layer:** 10 neurons with Softmax activation.

**Training Configuration:**
- Optimizer: Adam (implemented from scratch)
- Loss Function: Categorical Cross-Entropy
- Batch Size: 64
- Epochs: 10
- Learning Rate: 0.01

## Results

| Metric | Score |
|---|---:|
| Training Accuracy | 97.66% |
| Test Accuracy | 95.42% |

The model was also evaluated visually by comparing predicted labels against sample handwritten digit images.

## Key Learnings

- Understanding neural network architecture and forward propagation.
- Implementing backpropagation and gradient calculations.
- Understanding ReLU and Softmax activation functions.
- Implementing Categorical Cross-Entropy loss.
- Building the Adam optimizer, including momentum and bias correction.
- Training neural networks using mini-batch gradient descent.
- Understanding how weights and biases are updated during training.

## Limitations & Future Improvements

- The model uses fully connected layers and does not explicitly capture spatial patterns in images.
- Training and evaluation are implemented manually, without GPU acceleration.
- Performance could potentially improve with convolutional neural networks (CNNs).

**Future improvements:** Experimenting with CNN architectures, regularization techniques, and more advanced optimization strategies.

---

*This project was built to strengthen my understanding of the fundamentals of neural networks by implementing the core components from scratch rather than relying on high-level deep learning libraries.*
