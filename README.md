# NLP Architect Portfolio

A comprehensive collection of Natural Language Processing (NLP) implementations and experiments. This repository documents a journey through the core concepts of computational linguistics, from basic text preprocessing to advanced vectorization and classification techniques.

## 📂 Project Structure

The repository is organized into logical modules covering the end-to-end NLP pipeline:

### 1. Text Preprocessing & Cleaning
- **Regular Expressions**: Pattern matching and text extraction.
- **Tokenization**: Breaking text into meaningful units using `SpaCy` and `NLTK`.
- **Stemming & Lemmatization**: Normalizing words to their root forms.
- **POS Tagging**: Part-of-Speech tagging to understand grammatical structure.
- **NER (Named Entity Recognition)**: Identifying real-world objects like names, organizations, and locations.

### 2. Feature Engineering & Vectorization
- **Bag of Words (BoW)**: Converting text into fixed-length vectors.
- **N-Grams**: Capturing context with contiguous sequences of words.
- **TF-IDF**: Term Frequency-Inverse Document Frequency for importance weighting.
- **Word Embeddings**: Dense vector representations using `SpaCy` and `Gensim`.
- **FastText**: Library for efficient text classification and representation learning.

### 3. Modeling & Classification
- **Text Classification**: Building models to categorize text data.
- **Spam Detection**: Practical application of NLP for filtering spam.
- **Fake News Detection**: Analyzing datasets to distinguish real from fake news.

## 🛠️ Technologies & Libraries

- **Python**: Core programming language.
- **SpaCy**: Industrial-strength NLP.
- **NLTK**: Natural Language Toolkit for symbolic and statistical NLP.
- **Gensim**: Topic modeling and document similarity.
- **Scikit-learn**: Machine learning algorithms.
- **Pandas/NumPy**: Data manipulation and numerical analysis.

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/SanjayBukka/NLP-Architect-Portfolio.git
   ```
2. Install dependencies (ensure you have Python installed):
   ```bash
   pip install spacy nltk gensim scikit-learn pandas
   python -m spacy download en_core_web_sm
   ```
3. Explore the Jupyter Notebooks (`.ipynb`) to see the code in action.

## 📊 Datasets

This portfolio includes work with various datasets, including:
- Spam/Ham dataset
- Fake vs Real News dataset

---
*Created by [Sanjay Bukka](https://github.com/SanjayBukka)*
