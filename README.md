# House Price Prediction

## Project Overview

This project focuses on predicting house prices using Machine Learning techniques. The goal is to analyze various house features and build predictive models that can estimate the price of a house accurately.

## Dataset

The project uses the Housing dataset, which contains information such as:

* Area
* Number of bedrooms
* Number of bathrooms
* Number of stories
* Parking availability
* Air conditioning
* Furnishing status
* House price (target variable)

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

## Project Tasks

### Task 1: Data Loading and Exploration

* Loaded the dataset using Pandas
* Explored dataset structure
* Identified features and target variable
* Checked for missing values

### Task 2: Data Cleaning

* Verified missing values and duplicates
* Converted categorical variables using one-hot encoding
* Prepared data for machine learning

### Task 3: Model Building

* Split data into training and testing sets (80:20)
* Trained Linear Regression model
* Trained Random Forest Regressor
* Evaluated models using MAE, RMSE, and R² Score

### Task 4: Data Visualization

* House Price Distribution Histogram
* Correlation Heatmap
* Actual vs Predicted Price Scatter Plot
* Feature Importance Analysis

### Task 5: Insights and Summary

* Identified key factors affecting house prices
* Compared model performance
* Generated business recommendations

## Results

The Linear Regression model achieved the best performance on this dataset with an R² Score of approximately 0.65. The analysis showed that area, bathrooms, parking, air conditioning, and number of stories are among the most important factors influencing house prices.

## Project Structure

HousePricePrediction/

├── analysis.ipynb

├── Housing.csv

├── summary.pdf

└── charts/

```
├── house_price_distribution.png

├── correlation_heatmap.png

├── actual_vs_predicted.png

└── feature_importance.png
```

## Conclusion

This project demonstrates the complete machine learning workflow, including data preprocessing, visualization, model development, evaluation, and interpretation. The results highlight how machine learning can support decision-making in the real estate industry.
