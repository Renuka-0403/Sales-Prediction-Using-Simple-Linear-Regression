# SALES PREDICTION USING LINEAR REGRESSION

## 1. Introduction

Sales prediction is an important application of Machine Learning in the retail industry. Businesses use historical sales data to understand sales patterns and estimate future sales. Accurate sales predictions help organizations make better business decisions, manage inventory and plan their business strategies.

In this project, a **Linear Regression** algorithm is used to predict sales based on numerical features available in a retail Superstore dataset. Python libraries are used for data loading, preprocessing, model training, prediction and evaluation.

## 2. Objectives

- To load and explore a retail sales dataset using Python.
- To identify suitable numerical input features.
- To select Sales as the target variable.
- To divide the dataset into training and testing sets.
- To train a Linear Regression model.
- To predict sales using the trained model.
- To evaluate model performance using Mean Absolute Error (MAE) and R² Score.

## 3. Dataset Description

**Dataset Name:** Superstore Dataset Final

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains retail transaction information, including product details, customer information, order dates, quantities, discounts, sales and profit.

### Important Attributes

| Attribute | Description |
|---|---|
| Row ID | Unique record identifier |
| Order Date | Date of the order |
| Region | Sales region |
| Category | Product category |
| Quantity | Number of products purchased |
| Discount | Discount provided |
| Profit | Profit earned |
| Sales | Sales amount (Target Variable) |

## 4. Software Requirements

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

### Installation Guide

Jupyter Notebook Installation Guide:

https://www.geeksforgeeks.org/installation-guide/install-jupyter-notebook-in-windows/

### Install Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib
```

## 5. Algorithm Used – Linear Regression

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

It establishes a mathematical relationship between input features and a target variable.

### General Equation

Y = b₀ + b₁X₁ + b₂X₂ + ... + bnXn

**Where:**

- Y = Predicted Sales
- X = Input features
- b₀ = Intercept
- b₁, b₂ = Model coefficients

In this project, Linear Regression learns the relationship between selected numerical features and Sales.

## 6. Methodology

The project follows these steps:

1. **Dataset Loading:** Load the Superstore CSV file using Pandas.
2. **Data Exploration:** Examine the dataset, column names, data types and missing values.
3. **Feature Selection:** Select suitable numerical features such as Quantity and Discount. Order Date is also converted into numerical year and month features.
4. **Target Selection:** Select Sales as the target variable.
5. **Data Splitting:** Divide the dataset into 80% training data and 20% testing data.
6. **Model Training:** Train the Linear Regression algorithm using the training dataset.
7. **Prediction:** Predict sales values using the testing dataset.
8. **Evaluation:** Evaluate the model using MAE and R² Score.
9. **Visualization:** Compare actual and predicted sales using a scatter plot.

## 7. Implementation

The project is implemented using Python in Jupyter Notebook.

## 8. Model Evaluation

The model performance is evaluated using the following metrics:

### Mean Absolute Error (MAE)

Mean Absolute Error measures the average absolute difference between actual and predicted sales values.

- A lower MAE indicates better prediction accuracy.
- It helps understand the average prediction error.

### R² Score

R² Score measures how well the model explains the variation in the target variable.

- A score closer to 1 generally indicates a better fit.
- A score of 0 indicates that the model does not improve on predicting the mean of the target values.
- A negative score indicates poor predictive performance compared with the mean baseline.

## 9. Expected Outcome

The project is expected to produce predicted sales values for the testing dataset.

The actual sales values are compared with the predicted values to understand the performance of the Linear Regression model.

The evaluation metrics, Mean Absolute Error (MAE) and R² Score, help measure the prediction performance.

The scatter plot provides a visual comparison between actual and predicted sales values.

## 10. Conclusion

This project demonstrates how Machine Learning can be applied to retail sales prediction using Python.

By using historical transaction data, a Linear Regression model is developed to estimate sales based on selected numerical features.

The evaluation metrics help assess the predictive performance of the model and provide an introduction to regression-based Machine Learning applications.

## 11. Future Enhancements

- Include additional relevant features to improve prediction performance.
- Experiment with other Machine Learning algorithms.
- Perform more detailed data preprocessing and feature engineering.
- Develop an interactive sales prediction application.
- Use larger datasets to study sales trends more effectively.

## 12. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Loading and Manipulation |
| NumPy | Numerical Operations |
| Scikit-learn | Machine Learning Model |
| Matplotlib | Data Visualization |
| Linear Regression | Sales Prediction Algorithm |
