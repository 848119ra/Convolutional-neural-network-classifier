# Fashion MNIST Classification with PyTorch

This project is a modified version of a Kaggle notebook that implements a Convolutional Neural Network (CNN) for classifying Fashion-MNIST images using PyTorch.

## 📋 Project Overview

The project trains a Convolutional Neural Network (CNN) on the Fashion-MNIST dataset using PyTorch. My goal was not to redesign the entire architecture, but to keep the original structure while applying a few small, meaningful improvements to training stability and generalization.

**Original Project**: [Fashion MNIST with Pytorch (93% Accuracy)](https://www.kaggle.com/code/pankajj/fashion-mnist-with-pytorch-93-accuracy)

## 🚀 Improvements Made

### 1. **Learning Rate Optimization**
- **Original**: Learning rate of 0.01
- **Improved**: Learning rate reduced to 0.001
- **Benefit**: Smoother and more stable convergence, reduced risk of diverging gradients

### 2. **Enhanced Regularization**
- **Original**: Only one dropout layer before the first fully connected layer
- **Improved**: Added an additional dropout layer before the final classifier
- **Benefit**: Provides mild regularization and reduces overfitting in the final dense layers

### 3. **Better Weight Initialization**
- **Added**: Kaiming Normal initialization for convolutional layers
- **Benefit**: Recommended for ReLU-based networks, improves training stability

### 4. **Optimized Batch Size**
- **Original**: Batch size of 100
- **Improved**: Batch size reduced to 64
- **Benefit**: Common default in PyTorch examples, better memory utilization

### 5. **Cleaner Training Workflow**
- **Removed**: Test set checks inside the training loop
- **Benefit**: Keeps the workflow cleaner and more organized

## 🏗️ Model Architecture

The CNN architecture consists of:
- Two convolutional layers with batch normalization and ReLU activation
- Max pooling layers
- Dropout layers for regularization
- Fully connected layers for classification

## 📊 Dataset

**Fashion-MNIST** - A modern alternative to the classic MNIST dataset, containing:
- 60,000 training images
- 10,000 test images
- 10 fashion categories
- 28x28 grayscale images

**Classes**: T-shirt/Top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle Boot
