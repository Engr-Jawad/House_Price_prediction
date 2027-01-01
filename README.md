
# House Price Prediction

An end-to-end Machine Learning project that analyzes housing data and predicts house prices using Python and Scikit-learn.

## Project Overview

The main goal of this project is to understand the factors that influence house prices and build machine learning models that can predict house prices based on different features.

This project covers the complete machine learning workflow, from data understanding and cleaning to model training, evaluation, and prediction.

## Project Objectives

- Understand the housing dataset.
- Perform data cleaning and preprocessing.
- Handle missing and invalid values.
- Perform Exploratory Data Analysis (EDA).
- Analyze relationships between features and house prices.
- Apply feature encoding and scaling.
- Train machine learning regression models.
- Evaluate model performance.
- Compare different regression algorithms.
- Predict house prices using the trained model.

## Dataset Information

The dataset contains the following features:

| Column | Description |
|---|---|
| Area_sqft | House area in square feet |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Floors | Number of floors |
| Age_years | Age of the house |
| Location | Location of the house |
| Garage | Garage information |
| Crime_Rate | Crime rate of the area |
| Distance_Center_km | Distance from city center |
| Price_PKR | House price in Pakistani rupees |

**Target Variable:** `Price_PKR`

## Project Structure

```text
House-Price-Prediction/
│
├── dataset/
│   └── house_prices.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   └── 04_model_training.ipynb
│
├── visualizations/
│
├── models/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Project Workflow

### 1. Data Understanding

- Load the dataset using Pandas.
- Examine dataset dimensions.
- Understand data types.
- Identify missing values.
- Generate descriptive statistics.

### 2. Data Cleaning

- Handle missing values.
- Remove unnecessary columns.
- Fix invalid values.
- Handle duplicate records.
- Standardize categorical values.
- Detect and handle outliers.

### 3. Exploratory Data Analysis (EDA)

- Analyze numerical features.
- Analyze categorical features.
- Study feature distributions.
- Identify correlations.
- Visualize relationships between house features and prices.

### 4. Data Preprocessing

- Separate input features and target variable.
- Apply One-Hot Encoding to categorical features.
- Apply feature scaling where necessary.
- Split data into training and testing sets.

### 5. Model Training

The following regression algorithms will be explored:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

### 6. Model Evaluation

Evaluate the models using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

Compare the results to identify the most suitable model.

### 7. House Price Prediction

Use the trained model to predict house prices for new, unseen house data.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

## Installation

Clone the repository:

```bash
git clone https://github.com/Engr-Jawad/House-Price-Prediction.git
```

Navigate to the project directory:

```bash
cd House-Price-Prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Future Improvements

- Experiment with advanced regression algorithms.
- Perform hyperparameter tuning.
- Apply cross-validation.
- Improve model accuracy.
- Build a complete machine learning pipeline.
- Develop a simple house price prediction application.

## Author

**Jawad Ali**

BS Computer Science Student | Data Science & Machine Learning Learner

GitHub: [Engr-Jawad](https://github.com/Engr-Jawad)

---

**Project Status:** In Progress
