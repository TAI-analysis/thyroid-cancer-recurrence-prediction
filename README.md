# Thyroid Cancer Recurrence Prediction

## Overview

This project explores the application of machine learning techniques to predict thyroid cancer recurrence following radioactive iodine (RAI) therapy.

The project focuses on building a structured machine learning pipeline, from data preprocessing and feature engineering to model training, hyperparameter optimization, and performance evaluation.

It consists of two main stages: preparing and processing the thyroid cancer dataset, followed by training and comparing multiple classification models to investigate their predictive performance.

## Project Objectives

- Build a systematic data preprocessing pipeline for thyroid cancer data.
- Handle missing values, duplicate records, and outliers.
- Transform categorical variables into machine-readable features.
- Address class imbalance using different sampling techniques.
- Train and optimize multiple machine learning classification models.
- Compare model performance using comprehensive evaluation metrics.

## Project Workflow

### 1. Data Preprocessing and Feature Engineering

The first stage focuses on preparing the raw dataset for machine learning.

**Data Cleaning**
- Missing value detection and visualization.
- Median imputation for numerical variables.
- Mode imputation for categorical variables.
- Duplicate record detection and removal.
- Outlier detection using the Interquartile Range (IQR) method.

**Feature Encoding**
- Label Encoding for binary categorical variables.
- One-Hot Encoding for multi-category variables.
- Encoding mapping preservation for consistent future transformations.

**Dataset Splitting**
- Separate features (X) and target variable (Y).
- Split the dataset into training (70%) and testing (30%) sets.
- Apply stratified sampling to maintain class proportions.

### 2. Handling Class Imbalance

To address the imbalance between recurrent and non-recurrent cases, three sampling techniques are explored:

- Random Oversampling: Increase minority-class samples through duplication.
- Random Undersampling: Reduce majority-class samples.
- SMOTE: Generate synthetic minority-class samples.

SMOTE is applied to the training set to obtain a more balanced dataset for model training.

### 3. Machine Learning Model Development

The second stage focuses on training and comparing different classification algorithms.

The implemented models include:

| Model | Description |
|---|---|
| Logistic Regression | Linear classification baseline |
| Decision Tree | Tree-based classification |
| Random Forest | Ensemble learning using multiple decision trees |
| XGBoost | Gradient boosting-based classification |

**Hyperparameter Optimization**

GridSearchCV is used to search for optimal hyperparameters.

- 5-fold cross-validation.
- F1-score as the model selection metric.
- Systematic parameter grid search.
- Selection of the best estimator based on cross-validation performance.

### 4. Model Evaluation and Comparison

The trained models are evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

Visualization techniques are also used to better understand model performance:

- Confusion matrices.
- Individual ROC curves.
- Comparative ROC curves.
- Feature importance analysis.
- Model performance comparison charts.

The models are ranked according to their F1-scores to identify the best-performing classifier.

## Tech Stack

| Category | Tools & Libraries |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Class Imbalance | Imbalanced-learn (SMOTE) |
| Gradient Boosting | XGBoost |
| Model Persistence | Pickle, Joblib |

## Repository Structure

```text
thyroid-cancer-recurrence-prediction/
│
├── README.md
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_preprocessing.md
│   └── 02_model_comparison.md
│
│
├── results/
│   ├── confusion_matrices/
│   ├── roc_curves/
│   └── model_comparison/
```

*Note: This is a suggested directory structure. Files can be organized according to the actual project implementation.*

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/thyroid-cancer-recurrence-prediction.git

cd thyroid-cancer-recurrence-prediction
```

Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost lightgbm joblib
```

## Key Takeaways

Through this project, I gained hands-on experience in:

- Building an end-to-end data preprocessing workflow.
- Applying feature encoding and transformation techniques.
- Understanding and addressing imbalanced classification problems.
- Implementing SMOTE for synthetic minority-class generation.
- Training and optimizing multiple machine learning algorithms.
- Evaluating classification models using different performance metrics.
- Interpreting model performance through statistical and visual analysis.

## Disclaimer

This project is developed for educational and research purposes only.

The models are intended to explore machine learning approaches to thyroid cancer recurrence prediction. They are not clinically validated and should not be used as a substitute for professional medical diagnosis or treatment decisions.

The availability and provenance of the dataset should be verified before redistribution. No identifiable patient information should be uploaded to this repository.

## Author

Developed as a machine learning and data analytics project.
