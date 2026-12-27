# NN Text Classification

A small neural network that sorts English sentences into two classes (label 0 or 1), written with Keras.

![Training and validation accuracy over 200 epochs](docs/images/accuracy.png)

*One run of `NN.py`: 97.0% on the training set and 66.9% on the held-out 20%. The gap shows the model overfits. Results vary between runs.*

## How it works

1. Lowercase the text and remove punctuation.
2. Turn each sentence into word counts with `CountVectorizer`.
3. Train a dense network with layers of 16, 8, 2 and 1 units for 200 epochs.
4. Predict labels for the test file and save them to `Results.csv`.

## Files

| File | Contents |
| --- | --- |
| `NN.py` | Preprocessing, model, training and prediction |
| `train_ex2_dl2021b.csv` | Labelled sentences |
| `test_ex2_dl2021b.csv` | Sentences to classify |

## Run it

    pip install tensorflow pandas scikit-learn nltk
    python NN.py

The script was written for Google Colab with Keras 2. To run it on your own computer, remove the line `uploaded = files.upload()`.
