# 🚕 Taxi Dataset Analysis

## 📌 Project Overview

This project uses the **Seaborn Taxis dataset** to perform data cleaning, exploratory data analysis, and visualization using Python.

The analysis focuses on taxi trips, fares, distances, tips, payment methods, and pickup boroughs.

## 🎯 Objectives

* Load and explore the Taxi dataset.
* Check and handle missing values.
* Convert columns to appropriate data types.
* Analyze taxi trip data using grouping and aggregation.
* Create different charts to identify patterns and relationships.

## 🛠️ Libraries Used

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
```

* **Pandas** – Data cleaning and analysis
* **Seaborn** – Dataset and statistical visualizations
* **Matplotlib** – Creating charts

## 🧹 Data Cleaning

Missing values were identified using `isnull()` and categorical missing values were handled using the **mode**.

Date and numerical columns were converted using `pd.to_datetime()` and `pd.to_numeric()`.

## 📊 Visualizations

The project includes:

* 📈 Line Chart – Average fare over time
* 📊 Bar Chart – Total fare by pickup borough
* 🥧 Pie Chart – Payment method distribution
* 📉 Histogram – Trip distance distribution
* 📦 Box Plot – Tips by pickup borough
* 📊 Count Plot – Number of trips by borough
* 🔵 Scatter Plot – Distance vs. fare
* 🔥 Heatmap – Correlation between numerical variables
* 🔗 Pair Plot – Relationships between numerical variables
* 🎻 Violin Plot – Fare distribution by payment method

## 📁 Project Structure

```text
Taxi-Dataset-Analysis/
│
├── Taxi_Dataset_Analysis.ipynb
└── README.md
```

## 🚀 Conclusion

This project demonstrates practical skills in **Python, Pandas, Seaborn, and Matplotlib**, including data cleaning, missing-value handling, aggregation, exploratory analysis, and data visualization.
