
# Titanic Survival Prediction 🚢

A Machine Learning classification project that predicts whether a passenger survived the Titanic disaster using passenger-related features.

## 📌 Project Overview

This project explores supervised Machine Learning techniques to predict passenger survival based on information such as passenger class, age, gender, fare, and family size.

The project focuses on understanding the complete Machine Learning workflow, from data preprocessing and exploratory data analysis to model training and evaluation.

## 🎯 Problem Statement

The objective is to build a classification model that predicts the survival status of Titanic passengers.

- 0: Did not survive
- 1: Survived

## 📊 Dataset

**Source:** OpenML Titanic Dataset

Dataset ID: 40945

Dataset link:
https://www.openml.org/search?type=data&sort=runs&id=40945

The dataset contains passenger information, including demographic and travel-related attributes.

### Features explored

- Pclass: Passenger class
- Sex: Passenger gender
- Age: Passenger age
- SibSp: Number of siblings/spouses aboard
- Parch: Number of parents/children aboard
- Fare: Ticket fare
- Embarked: Port of embarkation

**Target Variable:** Survived

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading
Loaded the Titanic dataset and explored its structure.

### 2. Data Preprocessing
- Checked missing values.
- Handled missing data.
- Encoded categorical variables.
- Selected relevant features.
- Prepared data for model training.

### 3. Exploratory Data Analysis (EDA)
- Analysed survival distribution.
- Explored passenger demographics.
- Examined relationships between features and survival.
- Visualized relevant patterns.

### 4. Model Building

Implemented and compared the following classification algorithms:

- K-Nearest Neighbors (KNN)
- Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM)

### 5. Model Evaluation

Evaluated model performance using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

## 📈 Results

Model performance is evaluated and compared using the metrics above.

| Algorithm | Accuracy |
|---|---|
| KNN | To be filled |
| Naive Bayes | To be filled |
| Logistic Regression | To be filled |
| SVM | To be filled |

*Results will reflect the actual experiment, preprocessing and test split used in the notebook.*

## 💡 Key Learnings

- Understanding supervised Machine Learning.
- Performing data preprocessing.
- Handling missing values and categorical variables.
- Implementing classification algorithms.
- Evaluating and comparing ML models.
- Understanding the importance of feature selection.

## 📁 Repository Structure

```text
Titanic-Survival-Prediction/
├── data/
├── notebooks/
├── images/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## 🚀 How to Run the Project

1. Clone this repository:

   git clone https://github.com/YOUR_USERNAME/Titanic-Survival-Prediction.git

2. Navigate to the project directory:

   cd Titanic-Survival-Prediction

3. Install the required libraries:

   pip install -r requirements.txt

4. Open the notebook:

   jupyter notebook

5. Run the notebook inside the notebooks folder.

Alternatively, open the notebook using Google Colab.

## 🔮 Future Improvements

- Hyperparameter tuning.
- Cross-validation.
- Feature engineering.
- Model optimization.
- Deploying the trained model using Streamlit.

## 👩‍💻 Author

Vanshika Dalal

Aspiring Data Science / Machine Learning Intern

GitHub: https://github.com/YOUR_USERNAME

LinkedIn: YOUR_LINKEDIN_PROFILE

---

If you found this project useful, feel free to explore the repository.
