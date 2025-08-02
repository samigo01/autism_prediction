
# 🧠 Autism Spectrum Disorder (ASD) Prediction – Machine Learning Project

## 📌 Overview

This project builds a machine learning model to predict the likelihood of Autism Spectrum Disorder (ASD) based on questionnaire data and demographic features. It utilizes various preprocessing techniques and classification algorithms to achieve high prediction accuracy.

---

## 🎯 Objective

To develop a binary classification model that identifies individuals who may be at risk of ASD using behavioral screening data. The goal is to assist in early-stage identification using a lightweight, interpretable model.

---

## 📊 Dataset

- The dataset includes:
  - Responses to behavioral screening questions
  - Demographic features like age, gender, ethnicity, and relation
  - ASD diagnosis label (`Yes` or `No`)

---

## 🔍 Workflow

### 1. Data Preprocessing
- Handling missing values and duplicates
- Encoding categorical features
- Feature selection and scaling
- Managing class imbalance using SMOTE

### 2. Model Building
- Models used:
  - Logistic Regression
  - Random Forest
  - XGBoost
- Evaluation using accuracy, F1-score, confusion matrix, ROC-AUC

### 3. Visualization
- Correlation heatmap
- Class distribution
- Performance comparison across models

---

## ✅ Results

- The XGBoost model achieved the highest accuracy and robustness in classification.
- SMOTE improved the handling of imbalanced class distributions.
- Visualization aided interpretability and insight into feature importance.

---

## 🧪 Technologies Used

- Python (Jupyter Notebook)
- Libraries:
  - pandas, numpy
  - matplotlib, seaborn
  - scikit-learn
  - imbalanced-learn
  - xgboost

---

## 📁 Repository Structure

```
autism-prediction/
│
├── Autism_Prediction.ipynb     # Jupyter Notebook with full ML pipeline
├── README.md                   # Project description
└── requirements.txt            # Python dependencies
```

---

## 🚀 Future Work

- Build a web interface using Streamlit for real-time prediction
- Extend to multi-class classification using ASD severity levels
- Deploy as a cloud-based REST API

---

## 🙌 Acknowledgments

- Dataset sourced from the UCI Repository / Kaggle
- Inspired by applications of AI in digital health and screening tools

---
