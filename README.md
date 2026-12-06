# Retail Demand Forecasting Using Machine Learning

## Project Overview

Retail Demand Forecasting is a data science and machine learning project that predicts daily product sales across multiple retail stores.

The project uses historical sales data to identify trends, patterns, and seasonality, engineer time-series features, train machine learning models, and evaluate their forecasting performance.

A Power BI dashboard is also developed to visualize actual sales, predicted sales, and model performance.

## Objectives

- Analyze historical retail sales data.
- Identify sales trends and seasonal patterns.
- Perform time-series feature engineering.
- Build and compare machine learning forecasting models.
- Evaluate model performance using regression metrics.
- Develop an interactive Power BI dashboard.

## Dataset

**Dataset:** Store Item Demand Forecasting Challenge

**Source:** [Kaggle – Store Item Demand Forecasting Challenge](https://www.kaggle.com/competitions/demand-forecasting-kernels-only)

The dataset contains:

- 913,000 records
- 10 stores
- 50 unique items
- Daily sales data from January 2013 to December 2017
- 4 columns: date, store, item, sales

## Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels
- Power BI
- Joblib
- Git and GitHub

## Project Workflow

### 1. Data Collection and Exploratory Data Analysis

- Loaded and inspected historical retail sales data.
- Analyzed sales distribution across stores and products.
- Examined monthly, yearly, and daily sales patterns.
- Checked missing values, duplicates, and data quality.

### 2. Time Series Analysis

- Visualized daily sales trends.
- Analyzed rolling averages.
- Investigated weekly and monthly seasonality.
- Performed seasonal decomposition.
- Applied Augmented Dickey-Fuller testing.
- Examined ACF and PACF plots.

### 3. Feature Engineering

Created features including:

- Date-based features: year, month, day, weekday, week, quarter.
- Lag features: 1-day, 7-day, and 30-day sales.
- Rolling averages: 7-day and 30-day windows.

Used chronological train-test splitting to preserve time order and shifted rolling features to prevent target leakage.

### 4. Model Development

Implemented and compared:

- Seasonal Naive Baseline
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

The Random Forest model achieved the best performance among the evaluated models.

### 5. Model Evaluation

Evaluated models using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

**Best Model: Random Forest Regressor**

| Metric | Result |
|---|---:|
| MAE | 6.26 |
| RMSE | 8.16 |
| R² Score | 0.9334 |

The model achieved an R² score of approximately 93.34% on the test dataset.

## Power BI Dashboard

Developed an interactive dashboard with two pages.

**Page 1 – Sales Overview**
- Total Actual Sales
- Total Predicted Sales
- Average Prediction Error
- Actual vs Predicted Daily Sales
- Store and Item slicers

**Page 2 – Forecast Analysis**
- MAE, RMSE, and R² KPI cards
- Actual vs Predicted Sales scatter plot
- Prediction Error vs Actual Sales scatter plot
- Store-wise Prediction Error
- Item-wise Prediction Error

## Project Structure

```text
Retail-Demand-Forecasting/
│
├── data/
│   ├── raw/
│   │   └── train.csv
│   │
│   └── processed/
│       ├── retail_sales_features.csv
│       ├── train_features.csv
│       ├── test_features.csv
│       └── powerbi_forecast_data.csv
│
├── notebooks/
│   ├── 01_Data_Collection.ipynb
│   ├── 02_Time_Series_Analysis.ipynb
│   ├── 03_Feature_Engineering.ipynb
│   ├── 04_Forecasting_Models.ipynb
│   └── 05_Model_Evaluation.ipynb
│
├── models/
│   └── random_forest_model.pkl
│
├── Retail_Demand_Forecasting.pbix
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Download the dataset from Kaggle.
4. Place `train.csv` inside `data/raw/`.
5. Run the Jupyter notebooks in numerical order.
6. Open the Power BI file to explore the dashboard.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels joblib jupyter
```

## Important Forecasting Note

The evaluation uses a rolling one-day-ahead forecasting setup. Previous actual sales observations are available when generating subsequent predictions. Therefore, the reported test performance should not be interpreted as a fixed-origin forecast of the entire year without access to later actual sales.

## Key Learnings

- Exploratory Data Analysis
- Time Series Analysis
- Feature Engineering
- Machine Learning Model Comparison
- Model Evaluation
- Power BI Dashboard Development
- End-to-end Data Science Workflow

## Author

**Tejas Thete**

Data Science | Machine Learning | Python | SQL | Power BI
