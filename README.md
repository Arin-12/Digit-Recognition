# MNIST CNN Model

This notebook trains a Convolutional Neural Network (CNN) on the MNIST dataset to classify handwritten digits.

## Dataset

The MNIST dataset consists of 60,000 training images and 10,000 testing images of handwritten digits (0-9). Each image is a 28x28 pixel grayscale image.

## Model Architecture

The CNN model used in this notebook has the following architecture:

- Two convolutional layers with ReLU activation and Batch Normalization, followed by MaxPooling layers.
- A Flatten layer to convert the 2D feature maps into a 1D vector.
- Two dense layers with ReLU activation and Dropout for regularization.
- A final dense layer with Softmax activation for classification.

## Training

The model is trained using the Adam optimizer and categorical cross-entropy loss function for 10 epochs.

## Evaluation

The model is evaluated on the test set to measure its accuracy and loss.

## Usage

1. Run all the cells in the notebook to train the model.
2. The trained model is saved as 'mnist_cnn_model.h5'.
3. You can use the saved model to predict handwritten digits on new images.
