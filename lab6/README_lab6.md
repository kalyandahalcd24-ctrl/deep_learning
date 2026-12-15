# Music Generation Using Bidirectional LSTM

## Project Overview

This project demonstrates a simple sequence-based music note generation
model using a Bidirectional Long Short-Term Memory (BiLSTM) neural
network built with TensorFlow and Keras.

The notebook creates synthetic note sequences, trains the model to
predict the next note in each sequence, and generates a new sequence of
notes. It also visualizes the generated notes as a piano-roll-style
heatmap.

## Technologies and Libraries

-   Python
-   NumPy
-   Matplotlib
-   Seaborn
-   TensorFlow / Keras

## Data Preparation

The notebook creates synthetic data rather than loading a real music
dataset.

-   Number of possible note values: 50
-   Sequence length: 30
-   Number of sequences: 1,000
-   Random seed: 42

Each sequence is split into input notes and the corresponding next-note
targets. Both are converted to one-hot encoded representations using
Keras.

## Model Architecture

The model is a Keras Sequential model containing:

1.  Input layer with shape `(sequence_length - 1, num_notes)`
2.  Bidirectional LSTM layer with 128 units and `return_sequences=True`
3.  A second Bidirectional LSTM layer with 128 units and
    `return_sequences=True`
4.  TimeDistributed Dense output layer with 50 units and Softmax
    activation

## Model Compilation

The model is compiled with:

-   Optimizer: Adam
-   Learning rate: 0.001
-   Loss function: Categorical cross-entropy
-   Metric: Accuracy

## Training

The model is trained using:

-   Epochs: 20
-   Batch size: 64
-   Validation split: 20%

The notebook displays the model summary and records training and
validation accuracy and loss.

## Visualizations

Two training graphs are displayed:

-   Training and validation accuracy over epochs
-   Training and validation loss over epochs

After training, a Seaborn heatmap displays the generated note sequence
in a piano-roll-style visualization.

## Music Generation

The `generate_music()` function:

1.  Takes a starting note sequence.
2.  Uses the trained model to predict the next note.
3.  Selects the note with the highest predicted probability.
4.  Adds the predicted note to the generated sequence.
5.  Updates the input sequence and repeats until the requested number of
    notes is generated.

The notebook generates 50 notes and prints their note indices.

## How to Run

1.  Install Python and the required libraries.
2.  Open `lab6.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3.  Run the notebook cells in order.

Install the dependencies with:

``` bash
pip install numpy matplotlib seaborn tensorflow jupyter
```

## Project Files

-   `lab6.ipynb` --- notebook containing synthetic data preparation,
    BiLSTM model creation, training, music-note generation, and
    visualizations.
-   `README.md` --- project description and instructions.

## Note

The notebook uses randomly generated note indices, not recordings or a
real music dataset. The generated output is a sequence of note indices;
the notebook does not convert those indices into audible music.
