
# Breast Cancer Classification

## Project Overview

This project focuses on classifying breast cancer tumors as **Benign** or **Malignant** using Machine Learning techniques.

The project uses the **Wisconsin Diagnostic Breast Cancer (WDBC)** dataset from the UCI Machine Learning Repository.

Two classification algorithms were implemented and compared:

- K-Nearest Neighbors (KNN)
- Logistic Regression

The main goal is to compare their performance using different evaluation metrics and identify the better-performing model.

## Dataset

- **Dataset Name:** Wisconsin Diagnostic Breast Cancer (WDBC)
- **Source:** UCI Machine Learning Repository
- **Samples:** 569
- **Original Features:** 30
- **Features Used for Training:** 24
- **Classes:** Benign and Malignant

Six highly correlated features related to Perimeter and Area were removed to reduce redundancy, leaving 24 features for model training.

**Dataset Link:**

https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

The dataset is not included in this repository. Download it from the source above before running the notebook.

## Project Workflow

The project follows these main steps:

1. Data Loading
2. Data Exploration and Visualization
3. Data Preprocessing
4. Feature Selection
5. Train-Test Splitting
6. Feature Scaling
7. Hyperparameter Tuning using Cross-Validation
8. Model Training
9. Model Evaluation
10. Performance Comparison

## Machine Learning Models

### 1. K-Nearest Neighbors (KNN)

KNN classifies a sample based on the majority class among its nearest neighbors.

- Different values of K from 1 to 20 were tested.
- The best value was selected using 5-Fold Stratified Cross-Validation.
- **Best K:** 3
- **Cross-Validation Accuracy:** 96.70%
- StandardScaler was applied to scale the features.

### 2. Logistic Regression

Logistic Regression is a classification algorithm that estimates the probability of a sample belonging to a particular class.

- Different values of C were tested: `[0.001, 0.01, 0.1, 1, 10, 100, 1000]`
- The best value was selected using 5-Fold Stratified Cross-Validation.
- **Best C:** 1
- **Cross-Validation Accuracy:** 97.14%
- C = 1 and C = 10 achieved the same cross-validation accuracy. C = 1 was selected because it provides stronger regularization.
- StandardScaler was applied to scale the features.

## Model Evaluation

K and C were selected using 5-fold stratified cross-validation on the training set. The test set was used only for final evaluation.

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- AUC Score

Learning curves and validation curves were also used to analyze model performance.

## Results and Comparison

The final evaluation was performed on the test set containing 114 samples.

Malignant was treated as the positive class, as detecting malignant cases is particularly important in medical diagnosis.

| Metric | KNN | Logistic Regression |
|---|---:|---:|
| Cross-Validation Accuracy | 96.70% | 97.14% |
| Test Accuracy | 92.11% | 96.49% |
| Malignant Precision | 97% | 97% |
| Malignant Recall | 81% | 93% |
| Malignant F1-Score | 88% | 95% |
| AUC | 0.965 | 0.996 |
| False Negatives (missed malignant cases) | 8 | 3 |
| False Positives | 1 | 1 |

### Conclusion

Based on the evaluation results, Logistic Regression achieved better overall performance than KNN.

It achieved higher test accuracy, malignant recall, F1-score, and AUC, and missed fewer malignant cases, making it the better-performing model in this experiment.

These results are based on a single test set of 114 samples. Further evaluation on additional data is needed to assess the model's performance more reliably.

## How to Run

1. Download `Breast Cancer.ipynb` from this repository.
2. Download the dataset from the UCI link provided above.
3. Extract the downloaded ZIP file and rename `wdbc.data` to `wdbc.csv`.
4. Place `wdbc.csv` in the same folder as the notebook.
5. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn notebook
   ```

6. Open the notebook using VS Code or Jupyter Notebook.
7. Run the cells in order.

## Project Files

- `Breast Cancer.ipynb`: Jupyter Notebook containing the implementation, analysis, visualizations, and evaluation.
- `Breast Cancer Presentation.pptx`: Project presentation.

## Team Members

- صالح ياسر صالح عبد اللطيف رزق
- طه محمد أحمد طه صالح
- سمير محمد محمد المنسي أحمد
