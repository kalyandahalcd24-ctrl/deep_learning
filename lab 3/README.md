# MNIST Digit Classification Using CNN

## Project Overview

This project builds a Convolutional Neural Network (CNN) using
TensorFlow and Keras to classify handwritten digits from the MNIST
dataset. The model recognizes images of digits from **0 to 9**.

## Dataset

The project uses the MNIST dataset provided by
`tensorflow.keras.datasets`.

-   Training images and labels are loaded from the MNIST training set.
-   Test images and labels are loaded from the MNIST test set.
-   Each image is a 28 × 28 grayscale image.

The notebook reshapes the images to include a channel dimension and
normalizes pixel values to the range 0 to 1.

## Technologies and Libraries

-   Python
-   TensorFlow / Keras
-   Matplotlib

## Model Architecture

The notebook defines a Sequential CNN with the following layers:

1.  Input layer --- image shape `(28, 28, 1)`
2.  Convolutional layer --- 32 filters, 3 × 3 kernel, ReLU activation
3.  Max pooling --- 2 × 2
4.  Convolutional layer --- 64 filters, 3 × 3 kernel, ReLU activation
5.  Max pooling --- 2 × 2
6.  Convolutional layer --- 64 filters, 3 × 3 kernel, ReLU activation
7.  Flatten layer
8.  Dense layer --- 64 units, ReLU activation
9.  Output layer --- 10 units, Softmax activation

The model is compiled with the Adam optimizer, sparse categorical
cross-entropy loss, and accuracy as its evaluation metric.

## How to Run

1.  Install Python and the required libraries.
2.  Open `Untitled2.ipynb` in Jupyter Notebook, JupyterLab, or Google
    Colab.
3.  Run the notebook cells in order.

Install the dependencies with:

``` bash
pip install tensorflow matplotlib jupyter
```

TensorFlow downloads the MNIST dataset when the notebook first loads it,
so an internet connection may be required for the initial run.

## Training and Evaluation

The model is trained for **5 epochs**. The test dataset is used as
validation data during training and is also used for final evaluation.

After training, the notebook prints the test loss and test accuracy.

## Visualizations

The notebook plots two graphs:

-   Training accuracy and validation accuracy across epochs
-   Training loss and validation loss across epochs

These plots help show how the model performs during training.

## Project Files

-   `Untitled2.ipynb` --- notebook containing data preparation, CNN
    model creation, training, evaluation, and plots.
-   `README.md` --- project description and instructions.

## Expected Result

When the notebook runs successfully, it displays the test loss, test
accuracy, and training-history graphs. The actual accuracy is produced
by running the notebook and is not specified in advance.
