# 🧠 Fake News Detection System

A machine learning-based system for detecting fake news articles using NLP and classification algorithms.

## 📋 Overview

This system processes news articles, extracts features using TF-IDF vectorization, and classifies them as "Real News" or "Fake News" using Random Forest classifier (99.63% accuracy).

## 🏆 Performance

| Metric | Score |
|--------|-------|
| Test Accuracy | **99.77%** |
| Cross-Validation | 99.63% ± 0.05% |
| Precision/Recall | 100% |

## 🛠️ Features

- Text preprocessing (cleaning, lemmatization, stopword removal)
- TF-IDF feature extraction
- Multiple classifiers (Naive Bayes, Logistic Regression, SVM, Random Forest)
- Interactive Gradio web interface
- Model persistence

## 🚀 Quick Start

```bash
pip install pandas numpy scikit-learn nltk gradio
python -c "import nltk; nltk.download('stopwords punkt wordnet')"
