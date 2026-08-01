# Logistic Regression

A beginner-friendly walkthrough of logistic regression using `scikit-learn`, covering both a **single-feature (binary classification)** example and a **multi-feature (multi-class classification)** example.

## 📁 Contents

- `Logistic_Regression.ipynb` — main notebook
- `Assurance_5.csv` — dataset for the insurance-purchase example
- `iris_data_6.csv` — dataset for the Iris species example

## 📌 Overview

This notebook is split into two parts:

### 1. Binary Logistic Regression — Insurance Purchase Prediction
Predicts whether a person will buy insurance based on their **Age**.

- Loads and preprocesses `Assurance_5.csv` (converts `Bought Insurance` to binary: yes → 1, no → 0)
- Visualizes the relationship between age and purchase decision using `matplotlib` and `seaborn`
- Splits data into training/test sets (80/20)
- Trains a `LogisticRegression` model
- Evaluates predictions on the test set
- Demonstrates predictions on new/unseen ages (e.g., age 40, age 10)

### 2. Multinomial Logistic Regression — Iris Species Classification
Predicts the species of an Iris flower using **four features**: sepal length, sepal width, petal length, and petal width.

- Loads `iris_data_6.csv`
- Encodes species labels (`setosa` → 1, `versicolor` → 2, `virginica` → 3)
- Splits data into training/test sets (80/20)
- Trains a `LogisticRegression` model on multiple input variables

## 🛠️ Requirements

```bash
pip install pandas matplotlib seaborn scikit-learn
```

## ▶️ Usage

1. Clone this repository
2. Make sure `Assurance_5.csv` and `iris_data_6.csv` are in the same directory as the notebook
3. Open and run the notebook:

```bash
jupyter notebook Logistic_Regression.ipynb
```

## 📊 Key Concepts Demonstrated

- Data preprocessing (label encoding)
- Exploratory data visualization
- Train/test splitting
- Binary vs. multi-class logistic regression
- Making predictions on new data with a trained model

## 📝 Notes

- The insurance example shows why a simple linear fit isn't ideal for classification problems, motivating the use of logistic regression instead.
- This project is intended for learning/demonstration purposes rather than production use.

## 📄 License

Feel free to use and modify this project for educational purposes.
