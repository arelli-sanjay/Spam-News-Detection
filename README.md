#  Spam News Detection using Machine Learning

###  Introduction

This project builds a **Spam News Detection system** that classifies news articles as either **real or fake (spam)** using **Natural Language Processing (NLP)** and **Machine Learning**.
It applies data cleaning, feature extraction, and text classification techniques to identify misleading information automatically.
The project demonstrates the end-to-end application of ML in detecting fake news — a key challenge in today’s digital world.

---

###  Project Overview

The system follows a structured workflow:

1. **Data Loading** – Importing a labeled dataset of true and fake news articles.
2. **Text Preprocessing** – Cleaning text using tokenization, stopword removal, and stemming.
3. **Feature Extraction** – Converting text into numerical vectors using **TF-IDF Vectorization**.
4. **Model Training** – Using algorithms like **Logistic Regression**, **Naive Bayes**, and **SVM** for classification.
5. **Evaluation** – Measuring performance using accuracy, precision, recall, and F1-score.

---

###  Dataset Information

* The dataset contains labeled news articles categorized as **True** or **Fake**.
* Each record includes:

  * **Title**
  * **Text**
  * **Subject**
  * **Date**
* The dataset is stored locally as `dataset/fake_or_real_news.csv`.

---

###  Tools & Libraries Used

* **Python 3.12**
* **Pandas**, **NumPy** – Data preprocessing and manipulation
* **NLTK** – Text tokenization and normalization
* **Scikit-learn** – TF-IDF vectorization, model building, and evaluation
* **Matplotlib**, **Seaborn** – Performance visualization

---

###  Implementation Summary

* Loaded and cleaned the dataset using **Pandas**.
* Processed text data to remove noise and extract meaningful tokens.
* Converted text into TF-IDF features to represent words numerically.
* Trained multiple ML models and compared their performance.
* The **Logistic Regression model** achieved the best accuracy (~95%) in classifying fake vs. real news.

---

###  Results

| Model               | Accuracy | Precision | Recall | F1-Score |
| ------------------- | -------- | --------- | ------ | -------- |
| Logistic Regression | 95%      | 94%       | 95%    | 94%      |
| Naive Bayes         | 92%      | 91%       | 92%    | 91%      |
| SVM                 | 93%      | 92%       | 93%    | 92%      |

 The results confirm that traditional ML models, combined with TF-IDF features, can effectively classify news authenticity.

---


