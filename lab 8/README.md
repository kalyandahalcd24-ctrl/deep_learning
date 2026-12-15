# MNIST Image Denoising Using Autoencoder

## Project Overview

This project implements an **Autoencoder Neural Network** to remove
Gaussian noise from handwritten digit images using the MNIST dataset.

The model learns to reconstruct clean images from noisy input images. It
uses a deep neural network built with TensorFlow and Keras.

## Objective

-   Load the MNIST handwritten digit dataset.
-   Add Gaussian noise to the images.
-   Build and train an Autoencoder model.
-   Remove noise from the images.
-   Compare original, noisy, and denoised images.
-   Visualize training and validation loss.

## Technologies Used

-   Python
-   NumPy
-   Matplotlib
-   TensorFlow
-   Keras
-   MNIST Dataset

## Dataset

The project uses the MNIST dataset, which contains: - 60,000 training
images. - 10,000 testing images. - Image size: 28 × 28 pixels. -
Grayscale handwritten digits (0--9).

## Project Workflow

### 1. Import Libraries

Import NumPy, Matplotlib, and TensorFlow/Keras libraries.

### 2. Load Dataset

Load the MNIST handwritten digit dataset.

### 3. Data Preprocessing

-   Flatten 28 × 28 images into 784 pixels.
-   Convert pixel values into float format.
-   Normalize pixel values between 0 and 1.

### 4. Add Gaussian Noise

Add Gaussian noise with a noise factor of 0.2 to both training and
testing images.

### 5. Build Autoencoder

Create a neural network with the following architecture:

-   Input Layer: 784 neurons
-   Hidden Layer 1: 500 neurons
-   Hidden Layer 2: 300 neurons
-   Bottleneck Layer: 100 neurons
-   Hidden Layer 3: 300 neurons
-   Hidden Layer 4: 500 neurons
-   Output Layer: 784 neurons

ReLU activation is used in hidden layers, and Sigmoid activation is used
in the output layer.

### 6. Compile Model

-   Loss Function: Mean Squared Error (MSE)
-   Optimizer: Adam

### 7. Train Model

Train the autoencoder using: - Epochs: 2 - Batch Size: 200 - Input:
Noisy images - Target: Original clean images

### 8. Image Denoising

Use the trained model to predict and reconstruct clean images from noisy
test images.

### 9. Visualization

Display three types of images: - Original Images - Noisy Images -
Denoised Images

Also plot training loss and validation loss.

## How to Run the Project

1.  Install Python.
2.  Install the required libraries:

``` bash
pip install numpy matplotlib tensorflow
```

3.  Open the Jupyter Notebook:

``` bash
jupyter notebook
```

4.  Open `8.ipynb`.
5.  Run all cells.

**Note:** An internet connection may be required the first time to
download the MNIST dataset.

## Expected Output

-   Training and testing dataset shapes.
-   Confirmation that Gaussian noise was added.
-   Autoencoder model summary.
-   Training and validation loss.
-   Comparison of original, noisy, and denoised handwritten digits.
-   Autoencoder loss graph.

## Conclusion

This project demonstrates how an Autoencoder Neural Network can learn to
remove Gaussian noise from handwritten digit images. It reconstructs
cleaner images by learning important features from noisy input data.

The project provides a practical demonstration of deep learning and
image denoising using TensorFlow and Keras.
