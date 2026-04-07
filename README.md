# Handwritten Digit Classification using CNN (MNIST)

## Overview
This project aims to build a Convolutional Neural Network (CNN) model to classify handwritten digit images from the MNIST dataset. The model is designed to automatically learn patterns from image data and perform accurate classification without manual feature extraction.

## Objectives
- Develop a deep learning model for image classification  
- Compare optimizers: Adam, RMSProp, and SGD  
- Evaluate model performance using accuracy and loss metrics  
- Determine the best optimizer for optimal results  

## Model Architecture
The CNN model consists of:
- Convolutional layers for feature extraction  
- ReLU activation function  
- Max pooling layers for dimensionality reduction  
- Fully connected (dense) layer  
- Dropout layer to prevent overfitting  
- Output layer with softmax activation  

## Tools and Technologies
- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Scikit-learn  

## Results
The model achieved high accuracy across all experiments, with results above 98.9%.  

The best performance was obtained using:
- Optimizer: SGD  
- Epoch: 30  
- Accuracy: 99.34%  

The model shows stable training performance and good generalization on test data.

## Evaluation
Model performance was evaluated using:
- Accuracy score  
- Training and validation loss  
- Confusion matrix  

## Dataset
The dataset used in this project is the MNIST handwritten digits dataset, consisting of 28x28 grayscale images with 10 classes (digits 0–9).

## Key Insights
- SGD provided the best performance compared to Adam and RMSProp  
- Increasing the number of epochs improved performance up to a certain point  
- CNN is effective for extracting spatial features from image data  

## Author
Shafira Amanda Putri  
