# Breast Cancer machine learning project
## General info
This project focuses on the binary classification of breast cancer tumors as either Malignant or Benign using the Breast Cancer Wisconsin (Diagnostic) dataset.
The goal was to move beyond "black-box" models and provide an interpretable diagnostic tool that identifies the most significant physical characteristics of tumor cells.

## Dataset
The dataset consists of 569 instances with 30 numeric features derived from digitized images of a fine needle aspirate (FNA) of a breast mass.
- Target Classes: Malignant and Benign.
- Features: Mean, standard error, and "worst" (mean of the three largest values) measurements for characteristics like radius, texture, perimeter, area, smoothness, compactness, concavity, and symmetry.

## Project workflow
1. Exploratory Data Analysis
2. Preprocessing
3. PCA
   - Performed PCA to visualize the 30-dimensional data in 2D, confirming that the classes are largely separable.
4. Machine learning modeling
   Four different classifiers were tested and compared:
   - Logistic Regression
   - SVM
   - Decision Tree
   - Gradient Boosting
5. Results analysis
   - Performace metrics
   - ROC/AUC
   - SHAP

Training Strategy:
- **Grid search:** Used GridSearchCV to find the optimal hyperparameters for each model.
- **Malual overfitting control:** If it was necessary, I manually tuned hyperparameters to ensure the model generalizes well to unseen data.

## Structure
- dataset_figures/ - EDA visualizations (Distributions, Correlations, Pairplots, PCA)
- ML_results/ - Performance charts (ROC Curves, Confusion Matrices, SHAP plot, Classification reports)
- Breast_cancer_MLanalysis.ipynb - code
