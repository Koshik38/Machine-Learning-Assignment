# Problem Set 02 – Logistic Regression for Bank Marketing Dataset

## Objective
Predict whether a customer will subscribe to a term deposit based on banking and demographic information.

## Dataset
Bank Marketing dataset contains customer attributes like age, job, balance, education, marital status, loans, and previous marketing campaign results.

Target variable: `y` → yes/no

## Methodology
1. **Data Loading**: Load CSV file with semicolon separator (`;`).
2. **Preprocessing**: Convert categorical text columns to numeric using LabelEncoder.
3. **Train-Test Split**: 80% training, 20% testing.
4. **Model Selection**: Logistic Regression is used for binary classification.
5. **Training**: Fit model on training data.
6. **Prediction**: Predict target variable on test data.
7. **Evaluation**: Measure Accuracy and display Confusion Matrix.

## Result
- Accuracy: 0.885  
- Confusion Matrix: