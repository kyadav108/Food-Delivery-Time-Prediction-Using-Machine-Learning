# Food Delivery Time Prediction | Machine Learning & Deep Learning

## Problem Statement

Porter is India's largest marketplace for intra-city logistics, with more than 1,50,000 driver partners and 5+ million customers.

The dataset contains 175,777 records with 14 columns, representing different aspects of Porter's food delivery operations.

Porter works with multiple restaurants and a large network of delivery partners to deliver food orders to customers. One of the key challenges in this process is estimating how long each order will take to reach the customer.

The objective of this project is to develop a regression model that predicts food delivery duration based on various factors, including order details, restaurant information, estimated driving duration, and the availability and workload of delivery partners.


## Techniques Used

- **Data Cleaning:** Handled duplicates, invalid values, and categorical variables.
- **EDA:** Analysed delivery patterns, feature distributions, correlations, and outliers.
- **Feature Engineering:** Created time-based features and `orders_per_dasher` to capture delivery workload.
- **Model Development:** Built and compared Random Forest Regression and a fully connected Neural Network.
- **Model Evaluation:** Used chronological train-test splitting and evaluated models using MAE, RMSE, R², and predictions within ±5 minutes.

## Model Performance

| Metric | Random Forest (22 Features) | Neural Network (22 Features) |
|---|---:|---:|
| MAE | 1.2473 | **0.3038** |
| RMSE | 1.6917 | **0.3931** |
| R² Score | 0.9698 | **0.9984** |
| Within ±5 Minutes | 98.66% | **99.997%** |

## Key Findings

- `orders_per_dasher` and estimated driving duration were among the most important predictors in the Random Forest model.
- Removing four low-importance features slightly improved Random Forest performance.
- The Neural Network achieved better results across all reported evaluation metrics.


## Technologies Used

Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | PyTorch | Jupyter Notebook
