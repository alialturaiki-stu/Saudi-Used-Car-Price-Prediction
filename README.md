# Saudi Used Car Price Prediction

## Project Overview

This project was developed as part of the ISE 291 – Introduction to Data Science course at King Fahd University of Petroleum and Minerals (KFUPM).

The objective is to analyze the Saudi used car market and predict vehicle prices based on features such as manufacturer, model year, mileage, and vehicle specifications.

## Dataset

The project uses real used car listings from the Saudi Arabian market, obtained through Kaggle.

- Original observations: 8,248
- Original variables: 15
- Observations after cleaning: 5,474
- Input features: 11

## Project Workflow

- Data Discovery and Quality Assessment
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Model Planning and Building
- Model Evaluation and Comparison
- Results and Recommendations

## Machine Learning Models

Three regression models were implemented and compared using five-fold cross-validation:

- Ordinary Least Squares (OLS)
- Ridge Regression
- Lasso Regression

## Model Performance

Lasso Regression was selected as the final model based on its cross-validation performance.

| Evaluation Metric | Result |
|---|---:|
| Cross-Validation MAE | 25,515.68 SAR |
| Test RMSE | 59,176.39 SAR |
| R² Score | 0.53 |

The model explained approximately 53% of the variation in used car prices.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Conclusion

This project demonstrates the practical application of data science and machine learning in analyzing the Saudi used car market and supporting more informed pricing decisions.

Future improvements could include collecting more recent data, incorporating additional vehicle features, and improving prediction accuracy.

## Acknowledgments

This project was completed as a collaborative academic team project at KFUPM.
