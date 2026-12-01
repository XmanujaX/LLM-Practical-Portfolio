# Lab 1 – Sentiment Analysis Using Traditional Machine Learning

**Student:** [Your Name]
**Module:** PUSL3205 - Large Language Models and Generative AI

## Overview
In this lab, I implemented a traditional NLP pipeline using Google Colab to classify sentences as either positive or negative. The process involved text preprocessing (cleaning, lowercasing, removing punctuation), exploratory data analysis, vectorizing the text into a TF-IDF matrix, and training a Logistic Regression model.

## Contents
* `Lab1_Sentiment_Analysis.ipynb` – The Google Colab notebook containing the complete ML pipeline.
* `amazon_cells_labelled.txt` – The dataset used (from UCI Machine Learning Repository).
* `screenshots/` – Evidence of the code running and output.

## Setup Summary
| Feature | Implementation |
|---|---|
| **Environment** | Google Colab |
| **Dataset** | UCI Sentiment Labelled Sentences |
| **Vectorization** | TF-IDF (Scikit-learn) |
| **Model** | Logistic Regression |
| **Metrics** | Accuracy, Precision, Recall, F1-Score |

## Key Takeaways
* Learned the importance of text preprocessing (removing noise like punctuation).
* Understood how TF-IDF assigns weights to words based on their importance.
* Successfully trained a baseline ML model to classify unseen text.