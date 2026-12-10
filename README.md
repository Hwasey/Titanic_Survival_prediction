# Titanic Survival Prediction

An end-to-end **binary classification** project that predicts whether a passenger survived the Titanic disaster using passenger and travel-related features. The notebook explores the dataset, builds preprocessing pipelines, trains four classifiers, and compares their test-set performance.

## Project overview

- **Dataset:** OpenML Titanic dataset (1,309 rows and 14 original columns).
- **Target:** `survived` — `0` = did not survive, `1` = survived.
- **Input features:** `pclass`, `sex`, `age`, `sibsp`, `parch`, `fare`, and `embarked`.
- **Models:** K-Nearest Neighbors, Gaussian Naive Bayes, Logistic Regression, and Support Vector Machine.
- **Preprocessing:** median imputation and standard scaling for numerical data; most-frequent imputation and one-hot encoding for categorical data.
- **Evaluation:** stratified 80/20 train/test split with `random_state=42`.

## Model results

The scores below are copied from the executed notebook currently included in this repository. Precision, recall, and F1-score refer to the positive class (`survived = 1`).

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| K-Nearest Neighbors | 79.77% | 72.82% | 75.00% | 73.89% |
| Gaussian Naive Bayes | 79.39% | 71.70% | 76.00% | 73.79% |
| Logistic Regression | 80.92% | 77.17% | 71.00% | 73.96% |
| **Support Vector Machine** | **83.97%** | **82.22%** | **74.00%** | **77.89%** |

**Best result in this experiment:** Support Vector Machine achieved the highest test accuracy and F1-score among the four models. These numbers represent one train/test split, not a cross-validation estimate.

## Exploratory data analysis

### Survival distribution
![Titanic survival distribution](images/survival_distribution.png)

### Survival by gender
![Survival by gender](images/survival_by_gender.png)

### Numerical feature correlation
![Feature correlation heatmap](images/correlation_heatmap.png)

### Model accuracy comparison
![Model accuracy comparison](images/model_comparison.png)

## Repository structure

```text
Titanic_Survival_prediction/
├── images/
│   ├── correlation_heatmap.png
│   ├── model_comparison.png
│   ├── survival_by_gender.png
│   └── survival_distribution.png
├── notebooks/
│   └── titanic_survival_prediction.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/anshpandey701/Titanic_Survival_prediction.git
cd Titanic_Survival_prediction
```

### 2. Create and activate a virtual environment (recommended)

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**
```powershell
py -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch the notebook

```bash
jupyter notebook
```

Open `notebooks/titanic_survival_prediction.ipynb` and run the cells from top to bottom.

You can also [open the notebook in Google Colab](https://colab.research.google.com/github/anshpandey701/Titanic_Survival_prediction/blob/main/notebooks/titanic_survival_prediction.ipynb).

> **Dataset download:** The notebook retrieves the Titanic dataset through scikit-learn's `fetch_openml` interface. An internet connection may be required on the first run.

## Methodology

1. Inspect the dataset dimensions, column types, summary statistics, and missing values.
2. Explore survival patterns through plots.
3. Select the seven input features listed above.
4. Split the data into training and test sets using stratification.
5. Apply numerical and categorical preprocessing through a `ColumnTransformer`.
6. Fit each classifier in a scikit-learn `Pipeline`.
7. Compare the classifiers using common evaluation metrics.

Keeping preprocessing inside the pipeline ensures that imputation, scaling, and encoding are fitted using the training data rather than the full dataset.

## Limitations and future work

This is a baseline model comparison using one train/test split and default or lightly configured classifiers. Further work could include cross-validation, hyperparameter tuning, feature engineering, ROC-AUC and precision-recall analysis, and model deployment. A single split can produce a different score from another split or software environment.

## Dataset and license

The notebook loads the **OpenML Titanic dataset** (dataset ID 40945) using `fetch_openml('titanic', version=1, as_frame=True)`. The dataset itself is retrieved at runtime and is not stored in this repository.

The MIT License in this repository applies to the project's original code and documentation. Third-party dataset rights and terms remain with their respective owners.

## Author

**Ansh Pandey**  
[GitHub: @anshpandey701](https://github.com/anshpandey701)
