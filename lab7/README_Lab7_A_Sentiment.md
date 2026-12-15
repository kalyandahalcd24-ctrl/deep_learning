# Lab 7 – Program A: IMDB Sentiment Analysis using Bidirectional LSTM

## Overview
This notebook classifies IMDB movie reviews as **positive** or **negative** using a Bidirectional LSTM neural network.

## Dataset
The notebook uses the IMDB dataset from `tensorflow.keras.datasets`.
- 25,000 training reviews and 25,000 test reviews
- Binary labels: `1` = positive, `0` = negative
- Top 10,000 most frequent words are retained
- Each review is padded or truncated to 200 tokens
- 20% of the training data is reserved for validation

## Model Architecture
1. Embedding layer: 10,000 vocabulary entries, 128-dimensional vectors
2. Bidirectional LSTM: 64 units in each direction, one final summary vector
3. Dropout: 0.5
4. Dense output: 1 neuron with sigmoid activation

## Compilation and Training
- Optimizer: Adam
- Loss: Binary crossentropy
- Metric: Accuracy
- Epochs: 5
- Batch size: 64

## Evaluation and Prediction
The notebook evaluates the model on the held-out IMDB test set, plots training/validation loss and accuracy, and defines `predict_sentiment()` to classify new text as Positive or Negative.

## Requirements
```bash
pip install tensorflow scikit-learn matplotlib numpy
```

## How to Run
1. Open `Lab7_A_Sentiment_Completed.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Run all cells from top to bottom.
3. Allow the IMDB dataset to download the first time.

## Expected Result
The reference lab material indicates approximately 86–88% test accuracy. Actual results can vary with the runtime and training.
