# Lab 7 – Program B: Reuters Topic Classification using Bidirectional LSTM

## Overview
This notebook classifies Reuters newswire stories into one of **46 topic categories** using a Bidirectional LSTM neural network.

## Dataset
The notebook uses the Reuters dataset from `tensorflow.keras.datasets`.
- Integer-encoded newswire sequences
- 46 topic labels (0–45)
- Top 10,000 most frequent words are retained
- Each sequence is padded or truncated to 200 tokens
- The built-in 80/20 training/test split is used
- 20% of the training data is used for validation during model fitting

## Model Architecture
1. Embedding layer: 10,000 vocabulary entries, 128-dimensional vectors
2. Bidirectional LSTM: 64 units in each direction, one final summary vector
3. Dropout: 0.5
4. Dense output: 46 neurons with softmax activation

## Compilation and Training
- Optimizer: Adam
- Loss: Sparse categorical crossentropy
- Metric: Accuracy
- Epochs: 10
- Batch size: 64
- Validation split: 20%

The labels are integer class IDs, so `sparse_categorical_crossentropy` is used rather than categorical crossentropy with one-hot labels.

## Evaluation and Prediction
The notebook evaluates the model on the Reuters test set, plots training/validation loss and accuracy, and predicts topic classes for the first five test samples using `numpy.argmax()`.

## Requirements
```bash
pip install tensorflow matplotlib numpy
```

## How to Run
1. Open `Lab7_B_Topic_Classification_Completed.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Run all cells from top to bottom.
3. Allow the Reuters dataset to download the first time.

## Expected Result
The reference lab material indicates approximately 65–72% test accuracy. Actual results can vary with the runtime and training.
