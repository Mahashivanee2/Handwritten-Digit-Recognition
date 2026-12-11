# Handwritten-Digit-Recognition

A deep learning project that recognises handwritten digits using MNIST dataset. This project implements and compares two architectures 
1.Artificial Neural Network
Uses flattened image pixels as input.
2.Convolutional Neural Network
Extracts spatial features from images using convolution and pooling layers.

The project was done on Google Colab using Tensorflow/Keras

## Models Implemented 

## 1.ANN

Input layer: 784 neurons
Hidden layer 1: 128 neurons (ReLU)
Hidden layer 2: 64 neurons (ReLU)
Output layer: 10 neurons (Softmax)
<img width="343" height="202" alt="image" src="https://github.com/user-attachments/assets/f91f017c-5d15-42cc-b072-d57b5b0cfde0" />

Test Accuracy: 97.67000079154968 %

<img width="553" height="525" alt="image" src="https://github.com/user-attachments/assets/1a03f902-e046-4ee2-a63b-166c1da71116" />

## 2.CNN

Conv2D: 32 filters, 3 × 3 kernel, ReLU
MaxPooling2D: 2 × 2
Conv2D: 64 filters, 3 × 3 kernel, ReLU
MaxPooling2D: 2 × 2
Flatten
Dense: 64 neurons (ReLU)
Output: 10 neurons (Softmax)
Test Accuracy: 99.18000102043152 %

<img width="311" height="205" alt="image" src="https://github.com/user-attachments/assets/c0464e41-7b54-4cfb-8768-9f2299ea6021" />
