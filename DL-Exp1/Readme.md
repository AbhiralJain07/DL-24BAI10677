# Handwritten Digit Recognition Using Artificial Neural Network (ANN)

## Objective
Develop an Artificial Neural Network (ANN) model to recognize handwritten digits (0–9) using the MNIST dataset.

## Dataset
- Dataset: MNIST
- Training Images: 60,000
- Testing Images: 10,000
- Image Dimensions: 28 × 28 pixels
- Classes: 10 (digits 0–9)

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

## Implementation Steps
1. Import required libraries.
2. Load the MNIST dataset.
3. Visualize handwritten digit images.
4. Normalize pixel values.
5. Flatten images into 784 features.
6. Build an Artificial Neural Network.
7. Train the model using backpropagation.
8. Evaluate classification accuracy.
9. Predict handwritten digits.

## ANN Architecture
- Input Layer: 784 neurons
- Hidden Layer 1: 128 neurons (ReLU)
- Hidden Layer 2: 64 neurons (ReLU)
- Output Layer: 10 neurons (Softmax)


## How to Run
Open the notebook in Google Colab and execute the cells sequentially.

## Expected Outcome
The trained ANN model will classify handwritten digits from 0 to 9 and calculate its classification accuracy.
