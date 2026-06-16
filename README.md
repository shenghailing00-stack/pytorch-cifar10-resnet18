# PyTorch ResNet18 on CIFAR-10

## 1. Project Overview

This project trains a modified ResNet18 model on the CIFAR-10 image classification dataset using PyTorch.

The purpose of this project is to practice the basic workflow of a deep learning experiment, including data loading, preprocessing, model construction, GPU training, evaluation, model saving, and visualization of training results.

## 2. Dataset

The dataset used in this project is CIFAR-10.

CIFAR-10 contains 60,000 color images from 10 classes.

- Training set: 50,000 images
- Test set: 10,000 images
- Image size: 32 × 32 × 3
- Number of classes: 10

Classes:

airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

## 3. Model

The model used in this project is a modified ResNet18.

The original ResNet18 is designed for larger ImageNet images. Since CIFAR-10 images are only 32 × 32, the model was modified as follows:

1. The first convolution layer was changed to a 3 × 3 convolution.
2. The original maxpool layer was replaced with Identity.
3. The final fully connected layer was changed from 1000 output classes to 10 output classes.

## 4. Training Settings

- Framework: PyTorch
- Platform: Google Colab
- GPU: Tesla T4
- Loss function: CrossEntropyLoss
- Optimizer: Adam
- Learning rate: 0.001
- Batch size: 128
- Epochs: 6

## 5. Results

The modified ResNet18 achieved a best test accuracy of 82.58% on CIFAR-10.

The training accuracy increased steadily during training. The test accuracy improved significantly in the first several epochs and reached the best result at epoch 5. The slight decrease in the final epoch may be caused by normal training fluctuation or early signs of overfitting.

## 6. Training Curves

### Loss Curve

![Loss Curve](loss_curve.png)

### Accuracy Curve

![Accuracy Curve](accuracy_curve.png)

## 7. Saved Files

- `cifar10_resnet18_training.ipynb`: training notebook
- `best_model.pth`: saved best model parameters
- `loss_curve.png`: training and test loss curve
- `accuracy_curve.png`: training and test accuracy curve
- `experiment_summary.md`: experiment summary

## 8. Reflection

Through this project, I practiced the complete basic workflow of a deep learning experiment:

1. Loading and preprocessing image datasets
2. Building a CNN-based image classification model
3. Training the model on GPU
4. Evaluating model performance
5. Saving the best model
6. Visualizing loss and accuracy curves

This project is an entry-level reproduction experiment for understanding computer vision model training.