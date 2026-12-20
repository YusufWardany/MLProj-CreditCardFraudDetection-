# 💳 Credit Card Fraud Detection

### 🤖 Machine Learning | Al-Alamein International University

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Machine-Learning-0A66C2?style=flat-square)](https://scikit-learn.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)

A machine learning project that analyzes credit card transactions and identifies potentially fraudulent activities using classification algorithms.

---

## 🎯 Project Objective

The main goal is to distinguish between:

- ✅ **Legitimate Transactions:** Normal credit card transactions.
- 🚨 **Fraudulent Transactions:** Unauthorized or suspicious transactions.

The project explores different machine learning models and compares their performance on a balanced dataset.

---

## 🔄 Machine Learning Workflow

The project follows these main steps:

1. 📥 **Data Collection:** Load the credit card transaction dataset.
2. 🧹 **Data Cleaning:** Check missing values and remove duplicate records.
3. 📊 **Data Analysis:** Explore transaction patterns and class distribution.
4. ⚖️ **Data Balancing:** Apply Under-Sampling to address class imbalance.
5. ✂️ **Data Splitting:** Split the dataset into 80% training and 20% testing data.
6. 🤖 **Model Training:** Train different machine learning models.
7. 📈 **Model Evaluation:** Compare training and testing performance.
8. 🔍 **Prediction:** Classify transactions as legitimate or fraudulent.

---

## ⚙️ Machine Learning Models

### 1. Logistic Regression
A classification algorithm used to predict whether a transaction is legitimate or fraudulent.

### 2. Decision Tree
A tree-based algorithm that makes predictions through a sequence of decision rules.

### 3. Linear Regression
An additional regression experiment used to explore model performance, although it is not designed for binary classification.

---

## 📊 Model Performance

Results from the notebook's balanced test dataset:

| Model | Training Score | Testing Score |
|---|---:|---:|
| **Logistic Regression** | 95.11% Accuracy | **92.11% Accuracy** |
| **Decision Tree** | 100% Accuracy | 88.95% Accuracy |
| **Linear Regression** | 63.46% R² | 62.36% R² |

### 💡 Key Insights

- **Logistic Regression** achieved the highest testing accuracy among the evaluated classification models.
- **Decision Tree** achieved 100% training accuracy but lower testing accuracy, indicating possible overfitting.
- **Linear Regression** was explored as an additional experiment, but classification models are more suitable for this task.

---

## 🧹 Dataset & Preprocessing

The project uses a credit card transaction dataset with the following characteristics:

- **275,190** legitimate transactions.
- **473** fraudulent transactions after duplicate removal.
- **29 input features** after removing the Time column.
- No missing values were found.

### ⚖️ Handling Class Imbalance

The original dataset is highly imbalanced, with far more legitimate transactions than fraudulent ones.

To address this, the project applies **Random Under-Sampling**:

- 473 legitimate transactions are randomly selected.
- All 473 fraudulent transactions are retained.
- The resulting dataset contains **946 balanced transactions**.

The data is then split using stratified sampling to maintain the class distribution.

---

## 📏 Evaluation Metrics

The project uses several evaluation methods:

| Metric | Purpose |
|---|---|
| **Accuracy** | Measures overall correct predictions. |
| **Precision** | Measures how many predicted fraud cases are actually fraudulent. |
| **Recall** | Measures how many actual fraud cases are detected. |
| **F1-Score** | Balances precision and recall. |
| **Confusion Matrix** | Shows correct and incorrect predictions. |
| **R² & MAE** | Used in the Linear Regression experiment. |

**Why do Precision and Recall matter?**

- High **Recall** helps detect more fraudulent transactions.
- High **Precision** reduces false fraud alerts.
- A good fraud detection system should balance both.

---

## 🧰 Libraries & Technologies

| Library | Purpose |
|---|---|
| **Pandas** | Dataset loading and manipulation. |
| **NumPy** | Numerical operations. |
| **Scikit-learn** | Model training, preprocessing, and evaluation. |
| **Matplotlib** | Data visualization. |
| **Seaborn** | Statistical charts and confusion matrices. |
| **Tkinter** | Desktop GUI components included in the notebook. |
| **PIL (Pillow)** | Image handling for the GUI. |

---

## 📁 Project Files

- 📓 [app.ipynb](app.ipynb) — Data analysis, preprocessing, model training, and evaluation.
- 📄 [Project Report](Proj%20report.docx) — Project documentation.
- 🖼️ [Project Image](CRD.jpg) — Project visual asset.

---

## ⚠️ Project Notes

- Under-Sampling reduces the number of legitimate transactions, so some original data is not used for training.
- The balanced test set does not reflect the real-world fraud rate.
- Accuracy alone is not enough to evaluate fraud detection performance.
- The current notebook scales the Amount feature before splitting the data; a future version should fit preprocessing steps only on training data to avoid data leakage.
- Random Forest and KNN are imported in the notebook but are not included in the evaluated model results.

---

## ✅ Conclusion

This project demonstrates how machine learning can help identify fraudulent credit card transactions.

By comparing Logistic Regression and Decision Tree, the project highlights the importance of data preprocessing, class balancing, and model evaluation.

**The main goal:** Detect suspicious transactions while reducing missed fraud cases and unnecessary alerts. 💳🛡️

---

<p align="center">
  <b>Analyze the Data. Train the Model. Detect the Fraud. 🚨</b>
</p>
