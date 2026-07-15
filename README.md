#  IMDB Sentiment Analysis using Deep Bidirectional LSTM

A Deep Learning project that performs **binary sentiment
classification** on IMDB movie reviews using a **Deep Bidirectional LSTM
(BiLSTM)** network built with TensorFlow/Keras.

##  Project Overview

This project classifies IMDB movie reviews as **Positive** or
**Negative** using a Deep Bidirectional LSTM model. It includes
preprocessing, tokenization, sequence padding, training, evaluation,
visualization, and custom prediction.

##  Features

-   Text preprocessing and cleaning
-   HTML tag removal
-   Tokenization and sequence padding
-   Deep Bidirectional LSTM architecture
-   Binary sentiment classification
-   Early Stopping & ReduceLROnPlateau
-   Confusion Matrix
-   Accuracy & Loss curves
-   Custom review prediction

##  Dataset

-   **Dataset:** IMDB Movie Reviews Dataset
-   **Samples:** 50,000
-   **Classes:** Positive / Negative

##  Technologies Used

-   Python
-   TensorFlow / Keras
-   NumPy
-   Pandas
-   Scikit-learn
-   Matplotlib
-   Seaborn

##  Model Architecture

``` text
Input Review
      │
      ▼
Text Cleaning
      │
      ▼
Tokenizer
      │
      ▼
Padding
      │
      ▼
Embedding
      │
      ▼
SpatialDropout1D
      │
      ▼
Bidirectional LSTM (128)
      │
      ▼
Dropout
      │
      ▼
Bidirectional LSTM (64)
      │
      ▼
Dropout
      │
      ▼
Dense (ReLU)
      │
      ▼
Dropout
      │
      ▼
Sigmoid Output
```

##  Hyperparameters

  Parameter                             Value
  --------------------- ---------------------
  Vocabulary Size                      10,000
  Max Sequence Length                     150
  Embedding Dimension                     100
  Batch Size                              256
  Optimizer                              Adam
  Loss                    Binary Crossentropy

##  Model Performance

-   **Accuracy:** \~86--87%
-   **ROC-AUC:** \~0.94

> Performance may vary slightly between runs because neural network
> training starts with random weight initialization.

##  Evaluation Metrics

-   Accuracy
-   Precision
-   Recall
-   F1-Score
-   ROC-AUC
-   Confusion Matrix

##  Project Structure

``` text
IMDB-Sentiment-Analysis-BiLSTM/
│
├── imdb_sentiment_analysis_bilstm.ipynb
├── imdb_bilstm_model.keras
├── confusion_matrix.png
├── training_curves.png
├── requirements.txt
├── README.md
└── LICENSE
```

## ▶ Example

``` python
predict_sentiment("This movie was absolutely fantastic!")
```

Output

``` text
Sentiment : Positive
Confidence: 0.97
```

##  Future Improvements

-   Attention Mechanism
-   GloVe Embeddings
-   GRU Comparison
-   BERT / Transformer Models
-   Hyperparameter Tuning

## 👨 Author

**Aamir Shahzad**

If you found this project helpful, consider giving it a ⭐ on GitHub.
