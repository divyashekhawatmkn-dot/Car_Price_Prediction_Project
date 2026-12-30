# 🚗 Ford Car Price Prediction

An EDA and Machine Learning project to analyze factors affecting used Ford car prices and predict their prices.

## 📊 Dataset
- File: `ford.csv`
- Rows: 17,966
- Columns: 9
- Missing Values: 0
- Target: `price`

## 🔍 EDA Insights
- Average car price: £12,280.
- Newer cars generally have higher prices.
- Mileage has a negative relationship with price.
- Engine size has a positive relationship with price.

## ⚙️ Data Preprocessing
- Separated features (X) and target (y).
- Applied One-Hot Encoding to categorical columns.
- Converted categorical data into numerical format.
- Prepared 34 features for machine learning.

## 🤖 Model Training & Comparison
- Trained two regression models.
- Compared their performance.
- Model 1 Accuracy (R² Score): **84%**
- Model 2 Accuracy (R² Score): **73%**

## 🛠️ Technologies Used
Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn

## 🚀 Next Steps
- Handle outliers.
- Improve model performance.
- Experiment with other regression algorithms.
