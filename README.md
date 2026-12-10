
# 🚢 Titanic Survival Prediction

An end-to-end Machine Learning classification project that predicts passenger survival on the Titanic using passenger-related information.

This project implements four supervised Machine Learning algorithms using Scikit-learn and compares their performance through multiple evaluation metrics.

---

## 📌 Project Overview

The objective of this project is to develop Machine Learning classification models that predict whether a passenger survived the Titanic disaster.

The project follows a structured Machine Learning workflow involving:

- Dataset exploration
- Exploratory Data Analysis (EDA)
- Feature selection
- Missing value handling
- Feature scaling and encoding
- Model training
- Model evaluation
- Performance comparison

## 🎯 Problem Statement

Predict whether a Titanic passenger survived (1) or did not survive (0) based on passenger information.

**Problem Type:** Supervised Binary Classification

**Target Variable:** `survived`

## 📊 Dataset Information

- **Dataset:** Titanic Dataset
- **Source:** OpenML
- **Loading Method:** Scikit-learn `fetch_openml()`
- **Version:** 1

### Selected Features

| Feature | Description |
|---|---|
| pclass | Passenger class |
| sex | Passenger gender |
| age | Passenger age |
| sibsp | Number of siblings/spouses aboard |
| parch | Number of parents/children aboard |
| fare | Passenger ticket fare |
| embarked | Port of embarkation |
| survived | Target variable |

The dataset is retrieved directly from OpenML when the notebook is executed.

## 🔍 Exploratory Data Analysis

The following exploratory analysis is performed:

- Dataset structure and dimensions
- Statistical summary
- Missing value analysis
- Survival distribution
- Survival comparison by gender
- Numerical feature correlation

### Visualizations

**1. Survival Distribution**

![Survival Distribution](Titanic%20survival%20prediction/images/survival_distribution.png)

**2. Survival by Gender**

![Survival by Gender](Titanic%20survival%20prediction/images/survival_by_gender.png)

**3. Numerical Feature Correlation**

![Correlation Heatmap](Titanic%20survival%20prediction/images/correlation_heatmap.png)

## ⚙️ Data Preprocessing

Scikit-learn Pipelines and ColumnTransformer are used for preprocessing.

### Numerical Features

- Median imputation for missing values
- StandardScaler for feature scaling

### Categorical Features

- Most frequent value imputation
- OneHotEncoder for categorical encoding

The preprocessing steps are fitted on the training data through the model pipeline to avoid data leakage.

## 🤖 Machine Learning Algorithms

Four classification algorithms are implemented:

1. K-Nearest Neighbors (KNN)
2. Gaussian Naive Bayes
3. Logistic Regression
4. Support Vector Machine (SVM)

### Train-Test Split

- Training data: 80%
- Testing data: 20%
- Random state: 42
- Stratification: Enabled

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| KNN | 79.77% | 72.82% | 75.00% | 73.89% |
| Naive Bayes | 79.39% | 71.70% | 76.00% | 73.79% |
| Logistic Regression | 80.92% | 77.17% | 71.00% | 73.96% |
| SVM | 83.97% | 82.22% | 74.00% | 77.89% |

**Best Performing Model: Support Vector Machine (SVM)**

SVM achieved the highest test accuracy of 83.97% and an F1-score of 77.89% in this experiment.

Precision, recall and F1-score represent the positive class (survived = 1).

### Model Comparison Visualization

![Model Comparison](Titanic%20survival%20prediction/images/model_comparison.png)

## 🛠️ Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook
- Git
- GitHub

## 📁 Project Structure

```text
Titanic-Survival-Prediction/
│
├── Titanic survival prediction/
│   │
│   ├── notebooks/
│   │   └── Titanic_Survival_Prediction_Final.ipynb
│   │
│   └── images/
│       ├── survival_distribution.png
│       ├── survival_by_gender.png
│       ├── correlation_heatmap.png
│       └── model_comparison.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## 🚀 How to Run the Project

### Option 1: Google Colab

Open the notebook directly in Google Colab:

[Open Titanic Notebook in Google Colab](https://colab.research.google.com/github/vanshikadalal1609/Titanic-Survival-Prediction/blob/main/Titanic%20survival%20prediction/notebooks/Titanic_Survival_Prediction_Final.ipynb)

Run all cells from top to bottom.

### Option 2: Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/vanshikadalal1609/Titanic-Survival-Prediction.git
```

**2. Navigate to the project directory**

```bash
cd Titanic-Survival-Prediction
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Open the notebook**

Open the notebook in Jupyter Notebook or JupyterLab.

An internet connection is required to retrieve the dataset from OpenML.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Understanding supervised Machine Learning
- Performing Exploratory Data Analysis
- Handling missing values
- Selecting relevant features
- Building preprocessing pipelines
- Implementing classification algorithms
- Evaluating models using multiple metrics
- Comparing Machine Learning model performance

## 🔮 Future Improvements

- Hyperparameter optimization
- Cross-validation
- Feature engineering
- Advanced classification models
- Model deployment using Streamlit
- Interactive survival prediction application

## 👩‍💻 Author

**Vanshika Dalal**

GitHub: [@Hwasey](https://github.com/Hwasey)

---

⭐ If you find this project useful, feel free to explore the notebook and its implementation.
