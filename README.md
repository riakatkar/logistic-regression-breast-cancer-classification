# Logistic Regression – Breast Cancer Classification

## Project Overview

This project demonstrates the implementation of **Logistic Regression**, a supervised Machine Learning algorithm used for binary classification.

The objective is to classify breast tumour observations as **Malignant** or **Benign** using the Breast Cancer Wisconsin Diagnostic dataset.

The project covers the complete Machine Learning workflow, from data exploration and preprocessing to model training and evaluation.

> **Disclaimer:** This project is created for educational purposes only. It is not a medical diagnostic tool and should not be used for clinical decisions.

## Dataset Information

- **Dataset:** Breast Cancer Wisconsin Diagnostic Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Observations:** 569
- **Features:** 30 numerical features
- **Target Variable:** Diagnosis
- **Classes:** Malignant and Benign

Class distribution:
- Malignant: 212
- Benign: 357

No external CSV download is required.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Understanding
- Loaded the dataset using Scikit-learn.
- Examined dataset dimensions and data types.
- Checked missing values and duplicate records.
- Analysed target class distribution.

### 2. Exploratory Data Analysis (EDA)
- Diagnosis distribution visualization.
- Feature comparison using boxplots.
- Correlation analysis using a heatmap.

### 3. Data Preprocessing
- Separated independent and dependent variables.
- Performed an 80:20 train-test split.
- Used stratified sampling to preserve class proportions.
- Applied StandardScaler through a Scikit-learn Pipeline.

### 4. Model Building
- Implemented Logistic Regression.
- Used L2 regularization (default).
- Trained the model using the training dataset.
- Generated class predictions and predicted probabilities.

### 5. Model Evaluation

Evaluated the model using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC
- ROC Curve

### 6. Additional Analysis
- Experimented with a different classification threshold.
- Analysed Logistic Regression coefficients.
- Visualized the most influential coefficients.

## Model Performance

The model was evaluated on 114 test observations.

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 98.25% |
| Precision (Benign) | 98.61% |
| Recall (Benign) | 98.61% |
| F1-Score (Benign) | 98.61% |
| ROC-AUC | 99.54% |

### Confusion Matrix

| | Predicted Malignant | Predicted Benign |
|---|---:|---:|
| Actual Malignant | 41 | 1 |
| Actual Benign | 1 | 71 |

The model correctly classified 112 out of 114 observations.

*Note: Results are from one train-test split with random_state=42. They are educational results, not evidence of clinical performance.*

## Key Learnings

Through this project, I explored:

- How Logistic Regression works for binary classification.
- The importance of feature scaling.
- How to build a machine Learning pipeline.
- The difference between predicted classes and predicted probabilities.
- How to interpret classification evaluation metrics.
- How classification thresholds influence predictions.
- How model coefficients help understand feature relationships.

## Repository Structure

```text
logistic-regression-breast-cancer-classification/
│
├── logistic_regression_breast_cancer.ipynb
│
└── README.md
```

## How to Run This Project

1. Clone this repository.

```bash
git clone https://github.com/riakatkar/logistic-regression-breast-cancer-classification
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open Jupyter Notebook.

```bash
jupyter notebook
```

4. Open `logistic_regression_breast_cancer.ipynb`.

5. Run all cells.

## Future Improvements

- Compare Logistic Regression with Decision Tree and Random Forest.
- Perform cross-validation.
- Compare L1 and L2 regularization.
- Explore feature selection.
- Evaluate probability calibration.

## Conclusion

This project helped me strengthen my understanding of Logistic Regression and its practical implementation using Python and Scikit-learn.

It also helped me understand why evaluating a classification model requires more than just accuracy.

**Learning Machine Learning one algorithm at a time!**
