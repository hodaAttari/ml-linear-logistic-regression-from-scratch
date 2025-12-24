# Machine Learning - Homework 2  
## Linear Regression & Logistic Regression

This repository contains my solutions for **Homework 2** of the *Machine Learning* course.

The assignment focuses on implementing **Linear Regression** and **Logistic Regression**, including data preprocessing, model training, and evaluation.

---

## Project Structure
.

├── q1.py # Linear Regression implementation (Bone Density Prediction)

├── q2.py # Logistic Regression implementation (User Churn Prediction)

├── ML-HW2.pdf # Homework description

├── HW2-Sol.pdf # Theoretical solutions (TA / reference solutions)

└── README.md

---

## Homework Overview

###  Question 1: Linear Regression
- Dataset containing patient information:
  - Age, Gender, Fracture History, Weight, Height, Drug Type, Waiting Time
- Target variable:
  - Bone Mineral Density (BMD)
- Tasks:
  - Data preprocessing and train-test split
  - Linear Regression training
  - Evaluation using:
    - MSE
    - RMSE
    - MAE
  - Analysis of model weights convergence during training

---

### Question 2: Logistic Regression (Churn Prediction)
- Predicting whether a music platform user has churned
- Implemented from scratch:
  - Sigmoid activation function
  - Weighted Cross-Entropy Loss
  - Gradient Descent optimization
- Preprocessing steps:
  - Handling missing values and outliers
  - One-hot encoding for categorical features
  - Feature standardization
- Evaluation:
  - Accuracy
  - Confusion Matrix
- Comparison with `scikit-learn`'s `LogisticRegression`
- Training on balanced vs imbalanced data

---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib / Seaborn (for visualization)

---

##  How to Run

1. Install dependencies:
```bash
pip install numpy pandas scikit-learn matplotlib seaborn
```
Run each question separately:
```
python q1.py
python q2.py
```

---
### Notes
- All implementations follow the concepts taught in the course.
- Logistic Regression in Q2 is implemented both from scratch and using scikit-learn for comparison.
- This repository is intended for educational purposes only.
