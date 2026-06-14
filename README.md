# ANN - Medical Insurance Cost Prediction

## Project Overview

This project uses an Artificial Neural Network (ANN) to predict medical insurance charges based on customer information such as age, BMI, smoking status, region, and number of children.

This is a Regression Problem and the target variable is:

- charges

---

## Dataset Information

Dataset Size:

- Rows: 1338
- Columns: 7

Features:

- age
- sex
- bmi
- children
- smoker
- region

Target:

- charges

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Missing value check
2. Binary encoding of:
   - sex
   - smoker
3. One-Hot Encoding of:
   - region
4. Feature Scaling using StandardScaler
5. Train-Test Split (80% Training, 20% Testing)

---

## ANN Architecture

Input Layer: 8 Features

Hidden Layer 1:
- Dense(64)
- ReLU Activation

Hidden Layer 2:
- Dense(32)
- ReLU Activation

Hidden Layer 3:
- Dense(16)
- ReLU Activation

Output Layer:
- Dense(1)

---

## Model Configuration

- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Epochs: 100
- Batch Size: 32

---

## Evaluation Results

| Metric | Value |
|----------|----------|
| MSE | 27,546,907.20 |
| RMSE | 5,248.51 |
| R² Score | 0.8226 |

---

## Observations

- The ANN model successfully learned patterns from the dataset.
- The model achieved an R² Score of 0.8226.
- Approximately 82.26% of the variance in insurance charges is explained by the model.
- The model demonstrates good predictive performance for insurance cost estimation.

---

## Files Included

- loan/insurance dataset CSV
- Jupyter Notebook
- trained_model.h5
- scaler.pkl
- README.md

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- TensorFlow / Keras
- Streamlit

---

## Author

Noman
