# Diamond Price Analysis

## Overview

This project focuses on analyzing and predicting diamond prices using machine learning techniques. It includes data preprocessing, exploratory data analysis (EDA), feature engineering, and regression model building.

The objective is to identify the key factors influencing diamond prices and build models that can accurately predict prices based on diamond attributes.

---

## Dataset

This project uses an external dataset.

- Dataset Source: *Diamonds Prices*  
- Dataset Link: *https://www.kaggle.com/datasets/nancyalaswad90/diamonds-prices*  

> Note: This dataset is not originally created by me. Proper credit belongs to the original source.

---

## Dataset Description

The dataset includes the following features:

- **Carat** – Weight of the diamond  
- **Cut** – Quality of the cut (Fair, Good, Very Good, Premium, Ideal)  
- **Color** – Diamond color grading (D–J)  
- **Clarity** – Measurement of internal defects  
- **Depth** – Total depth percentage  
- **Table** – Width of the diamond’s top  
- **Price** – Target variable  
- **x, y, z** – Physical dimensions of the diamond  

---

## Project Workflow

### 1. Data Loading
- Loaded dataset using Pandas
- Inspected structure and data types

### 2. Data Preprocessing
- Checked for missing values
- Handled categorical variables
- Cleaned and prepared dataset for modeling

### 3. Exploratory Data Analysis (EDA)
- Visualized feature relationships
- Used histograms, scatter plots, and correlation heatmaps
- Identified key influencing features

### 4. Feature Engineering
- Encoded categorical variables
- Scaled numerical features using StandardScaler

### 5. Model Building

The following models were implemented:

- Linear Regression  
- Ridge Regression  
- Decision Tree Regressor  
- Random Forest Regressor  

### 6. Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  
- R² Score  

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## Key Insights

- Carat weight is the most significant factor affecting price  
- Cut, clarity, and color also strongly influence pricing  
- Ensemble models like Random Forest perform better overall  
- Proper preprocessing improves model accuracy  

---

## Results Summary

| Model              | Performance |
|--------------------|------------|
| Linear Regression  | Very high accuracy |
| Random Forest      | Strong and stable performance |
| Decision Tree      | Moderate performance |
| Ridge Regression   | Improved regularization |

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/V0RTEXX99/Diamond-Price-Analysis-and-Prediction
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook:
   ```bash
   jupyter notebook diamond_price_analysis.ipynb
   ```

---

## Future Improvements

- Hyperparameter tuning  
- Use of advanced models (XGBoost, LightGBM)  
- Model deployment as a web application  
- Explainability using SHAP or feature importance  

---

## Author

Aayan Iqbal  
Aspiring Software Developer with interests in Machine Learning and Data Analysis
