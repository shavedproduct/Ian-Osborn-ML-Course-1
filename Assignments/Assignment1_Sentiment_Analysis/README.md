# 💬 Assignment 1: Sentiment Analysis of Customer Reviews

**Author:** Ian Osborn  
**Course:** ITAI Machine Learning  
**Notebook File:** [`FP_SentimentAnalysis_IanOsborn.ipynb`](./FP_SentimentAnalysis_IanOsborn.ipynb)  

---

## 📌 Problem Overview

In modern e-commerce and service industries, understanding customer sentiment at scale is vital for business success. Manually reviewing thousands of customer feedback submissions is inefficient and costly. 

This project builds an automated Natural Language Processing (NLP) sentiment classification pipeline designed to categorize movie and product reviews as **Positive** or **Negative**.

---

## 📊 Dataset & Exploratory Data Analysis (EDA)

* **Dataset Size:** 2,500 total reviews (Balanced: 1,250 Positive, 1,250 Negative).
* **Text Length Analysis:**
  * **Negative Reviews:** Mean character length = 39.6 chars (~6.4 words/review).
  * **Positive Reviews:** Mean character length = 41.6 chars (~6.8 words/review).

---

## 🔬 Approach & Technical Workflow

1. **Text Preprocessing & Cleaning:**
   * Lowercasing, removing punctuation, special characters, and HTML tags.
   * Tokenization and text normalization.
   * Vectorization via **TF-IDF (Term Frequency-Inverse Document Frequency)** generating a **39-feature** sparse matrix (vocab words: `acting`, `awesome`, `bad`, `boring`, `broke`, `direction`, etc.).

2. **Train/Test Split:**
   * **Training Set:** 2,000 samples (80%)
   * **Testing Set:** 500 samples (20%)

3. **Models Trained & Evaluated:**
   * **Logistic Regression:** Linear classifier optimized for TF-IDF feature weights.
   * **Multinomial Naive Bayes:** Probabilistic classifier suited for discrete word frequency distributions.

---

## 📈 Empirical Results & Performance

| Model | Train Accuracy | Test Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **1.00 (100%)** | **1.00 (100%)** | **1.00** | **1.00** | **1.00** |
| **Multinomial Naive Bayes** | **1.00 (100%)** | **1.00 (100%)** | **1.00** | **1.00** | **1.00** |

### Confusion Matrix Breakdown (500 Test Samples)
* **True Negatives (TN):** 250 / 250 (0 False Positives)
* **True Positives (TP):** 250 / 250 (0 False Negatives)

---

## 💡 Key Takeaways & Business Impact

* **Perfect Separation:** The 39 key sentiment vocabulary terms (e.g., *awesome*, *horrible*, *boring*, *masterpiece*) provided distinct decision boundaries for both Logistic Regression and Naive Bayes models.
* **Automated Triage:** Support teams can utilize this model to instantly flag negative customer sentiment and accelerate response times.

