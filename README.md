#  NLP Sentiment Analysis — Drug Review Dataset

## Overview

This project explores **Sentiment Analysis** on drug reviews from [Druglib.com](https://archive.ics.uci.edu/dataset/461/drug+review+dataset+druglib+com).
It applies a complete **Natural Language Processing (NLP)** pipeline — from text cleaning and tokenization to deep learning–based sentiment classification.

**Author:** *Lena Heisel*
**Course:** *Special Topics in Computer Engineering – NLP *

---

## Project Goals

The aim of this project is to:

* Analyze textual reviews of medical drugs.
* Predict **user sentiment** or **rating** based on written feedback.
* Compare the performance of different **neural network architectures** (RNN, LSTM, and BERT).

---

## Dataset

**Source:** [UCI Machine Learning Repository — Drug Review Dataset (Druglib.com)](https://archive.ics.uci.edu/dataset/461/drug+review+dataset+druglib+com)

Each record contains:

* **Drug Name**
* **Condition**
* **Review Text**
* **Rating**
* **Effectiveness**
* **Side Effects**

**Target Variables (labels):**

1. Rating
2. Effectiveness
3. Side Effects

---

## Workflow

### 1. Dataset Preprocessing

* Load dataset and inspect key statistics.
* Handle missing values.
* Normalize column structure.

### 2. Text Preprocessing

* **Sentence Segmentation:** Split reviews into sentences.
* **Word Tokenization:** Break sentences into words.
* **Normalization:**

  * Remove punctuation, special characters, and stopwords.
  * Apply **lemmatization** to get base word forms.

### 3. Keyword Extraction

* Identify most frequent words in the dataset.
* Visualize word frequency using a **Word Cloud**.

### 4. Model Training

Implemented models:

* **RNN** (Recurrent Neural Network)
* **LSTM** (Long Short-Term Memory)
* **BERT** (Bidirectional Encoder Representations from Transformers)

Each model was trained to classify sentiment or predict review ratings.

### 5. Model Evaluation

* Compare models using metrics such as **Accuracy**, **Precision**, **Recall**, and **F1-score**.
* Analyze overfitting and generalization ability.
* Discuss model behavior and challenges.

---

## Technologies & Libraries

| Category            | Libraries                                    |
| ------------------- | -------------------------------------------- |
| **Data Processing** | `pandas`, `numpy`, `scikit-learn`            |
| **NLP**             | `nltk`, `spacy`, `transformers`, `wordcloud` |
| **Modeling**        | `tensorflow`, `keras`, `torch`               |
| **Visualization**   | `matplotlib`, `seaborn`                      |

---

## Results & Discussion

* BERT achieved the **best overall accuracy and F1-score**, outperforming traditional RNN and LSTM models.
* The project demonstrates the strength of **pre-trained transformer architectures** for text-based sentiment prediction.
* Future improvements:

  * Use larger datasets.
  * Apply fine-tuning for domain-specific language.
  * Explore interpretability of predictions (e.g. SHAP, LIME).

---

## References

* UCI Machine Learning Repository: [Drug Review Dataset (Druglib.com)](https://archive.ics.uci.edu/dataset/461/drug+review+dataset+druglib+com)
* [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding (Devlin et al., 2018)](https://arxiv.org/abs/1810.04805)
* [Keras Documentation](https://keras.io/)
* [Hugging Face Transformers](https://huggingface.co/transformers/)
