
# PyTorch ResNet18 on CIFAR-10

## 1. Project Overview

This project trains a modified ResNet18 model on the CIFAR-10 image classification dataset using PyTorch.  
The goal is to practice the complete deep learning workflow, including data loading, preprocessing, model construction, GPU training, evaluation, model saving, and result visualization.

## 2. Dataset

Dataset: CIFAR-10

CIFAR-10 contains 60,000 color images from 10 classes.

- Training set: 50,000 images
- Test set: 10,000 images
- Image size: 32 × 32 × 3
- Number of classes: 10

Classes:

airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

## 3. Model

Model: Modified ResNet18

The original ResNet18 is designed for larger ImageNet images. Since CIFAR-10 images are only 32 × 32, the model was modified as follows:

1. The first convolution layer was changed to a 3 × 3 convolution.
2. The original maxpool layer was replaced with Identity.
3. The final fully connected layer was changed from 1000 output classes to 10 output classes.

## 4. Training Settings

- Framework: PyTorch
- GPU: Tesla T4
- Loss function: CrossEntropyLoss
- Optimizer: Adam
- Learning rate: 0.001
- Batch size: 128
- Epochs: 6

## 5. Results

Best test accuracy: 82.58%

Training and test accuracy increased significantly during the first several epochs.  
The best test accuracy was achieved at epoch 5.  
The test accuracy decreased slightly in the final epoch, which may be caused by normal training fluctuation or early signs of overfitting.

## 6. Saved Files

- best_model.pth: best model parameters
- loss_curve.png: training and test loss curve
- accuracy_curve.png: training and test accuracy curve

## 7. Reflection

Through this project, I practiced the basic workflow of deep learning experiments:

1. Loading and preprocessing image datasets
2. Building a CNN-based image classification model
3. Training the model on GPU
4. Evaluating model performance
5. Saving the best model
6. Visualizing loss and accuracy curves

This project serves as an entry-level reproduction experiment for understanding computer vision model training.
