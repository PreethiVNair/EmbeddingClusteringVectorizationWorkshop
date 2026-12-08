# Embedding Clustering and Vectorization Workshop

## Student Information

- **Student Name:** Preethi Vasudevan Nair
- **Student ID:** 9125985
- **Course:** PROG8245 – Machine Learning Programming
- **Institution:** Conestoga College
- **Submission Type:** Individual Workshop

## Project Overview

This workshop explores Natural Language Processing (NLP) techniques for generating word embeddings using Word2Vec and GloVe.

The objective is to implement and compare predictive and count-based word embedding models using the news category of the Brown Corpus. Both models are trained using the same normalized corpus to examine contextual and semantic relationships between words.

## Dataset Description

The Brown Corpus news category, available through the Natural Language Toolkit (NLTK), is used as the knowledge corpus for this workshop.

The dataset contains news articles covering topics such as politics, government, education and public events.

- **Dataset:** Brown Corpus – News Category
- **Source:** NLTK
- **Dataset Information:** https://www.nltk.org/book/ch02.html
- **Dataset Repository:** https://github.com/nltk/nltk_data
- **License and Usage Information:** https://www.nltk.org/nltk_data/
- **Corpus-Specific Usage Information:** https://github.com/nltk/nltk_data/blob/gh-pages/packages/corpora/brown.zip

### Dataset Statistics

| Description | Value |
|---|---:|
| Original sentences | 4,623 |
| Original tokens | 100,554 |
| Normalized sentences | 4,604 |
| Normalized tokens | 83,562 |
| Unique words after normalization | 11,151 |
| Final model vocabulary | 2,377 |

## Workshop Implementation

### 1. Document Collection

The news category of the Brown Corpus is collected using NLTK.

### 2. Tokenization and Normalization

The preprocessing pipeline includes:

- Retrieving tokenized sentences from the Brown Corpus.
- Converting words to lowercase.
- Removing non-alphabetic tokens.
- Retaining stop words to preserve contextual relationships.
- Maintaining sentence boundaries.

### 3. Word2Vec Predictive Model

The Word2Vec model is implemented using the Gensim library with the Skip-gram architecture.

The model learns word embeddings by predicting surrounding context words from a target word.

###  4. GloVe Count-Based Model

The GloVe model is implemented using NumPy because the `glove-python-binary` package is unavailable in the current Python environment.

The implementation includes:

- Building a word co-occurrence matrix.
- Applying distance-based weighting to context words.
- Training word embeddings using weighted least-squares loss.
- Using AdaGrad optimization to update model parameters.
- Visualizing the training loss.
- Finding similar words using cosine similarity.

Both Word2Vec and GloVe are trained using the same normalized corpus to provide a consistent comparison.

### 5. Model Comparison

The two models are compared based on their learning approaches, cosine similarity scores, semantic relationships and limitations.

### Conclusion

This workshop demonstrates how predictive and count-based models generate word embeddings using the same knowledge corpus. The results help explain the differences between Word2Vec and GloVe and how each model captures relationships between words.