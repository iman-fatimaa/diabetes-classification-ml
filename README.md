# 🩺 Diabetes Classification using Machine Learning

A machine learning project that predicts whether a patient has diabetes using clinical features from the **Pima Indians Diabetes Dataset**.

---

## 👩‍💻 Authors
- **Iman Fatima** — SP24-BCS-045

---

## 📌 Project Overview

| Detail | Info |
|---|---|
| **Dataset** | Pima Indians Diabetes Database |
| **Source** | [Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) |
| **Task** | Binary Classification (Diabetes: Yes / No) |
| **Samples** | 768 patients |
| **Features** | 8 clinical features |

---

## 📂 Dataset Features

| Feature | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-Hour serum insulin (mu U/ml) |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Diabetes likelihood based on family history |
| Age | Age in years |
| **Outcome** | **Target: 0 = No Diabetes, 1 = Diabetes** |

---

## ⚙️ Preprocessing Steps

1. **Replaced biological zeros** with `NaN` — features like Glucose and BMI cannot be 0
2. **Imputed missing values** using column medians
3. **Applied StandardScaler** for feature normalization
4. **Train/Test Split** — 80% training, 20% testing (stratified)

---

## 🤖 Models Trained

- Decision Tree Classifier
- Naïve Bayes (GaussianNB)
- K-Nearest Neighbors (KNN)
- Artificial Neural Network (ANN) — built with TensorFlow/Keras

---

## 📊 Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **Decision Tree** | **76.62%** | **65.00%** | **72.22%** | **68.42%** |
| ANN | 74.03% | — | — | 62.96% |
| KNN | 76.62% | — | — | 62.50% |
| Naive Bayes | 70.13% | — | — | 59.65% |

### 🏆 Best Model: Decision Tree
- Glucose & BMI identified as the **top predictive features**
- `max_depth=5` used to prevent overfitting
- Interpretable decision splits align with real medical thresholds

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.9-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.19-orange)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-latest-green)
![Pandas](https://img.shields.io/badge/Pandas-latest-lightgrey)
![NumPy](https://img.shields.io/badge/NumPy-latest-blue)

- **Python 3.9**
- **TensorFlow 2.19** / Keras
- **Scikit-learn** — Decision Tree, Naive Bayes, KNN, metrics
- **Pandas & NumPy** — data manipulation
- **Matplotlib & Seaborn** — visualization
- **Google Colab** — development environment

---

## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://github.com/iman-fatimaa/diabetes-classification-ml.git
cd diabetes-classification-ml
```

2. Install dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

3. Open the notebook:
```bash
jupyter notebook LabMidProject.ipynb
```

Or open directly in **Google Colab**.

---

## 📁 Project Structure

```
diabetes-classification-ml/
│
├── LabMidProject.ipynb   # Main project notebook
└── README.md             # Project documentation
```

---

## 📬 Contact

**Iman Fatima**
🔗 [GitHub](https://github.com/iman-fatimaa) 

---

> *Mid Project — Machine Learning Lab | Spring 2026*
