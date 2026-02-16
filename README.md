🚚 Day 15 – Delivery Data Cleaning (Python | Pandas)

This project is part of the 30 Days Data & Analytics Challenge and focuses on cleaning and preparing raw delivery order data using Python and Pandas.

Real-world datasets are often messy. This project simulates industry-level data issues such as incorrect delimiters, encoding errors from Excel, missing values, and inconsistent data types, and demonstrates how to fix them in a robust way.

📂 Dataset Overview

The raw dataset contains delivery order information including:

Order ID

Order Date

City

Restaurant

Customer ID

Order Value

Delivery Time (minutes)

Delivery Status

Payment Method

The file was originally exported from Excel, causing tab separation and encoding issues that required special handling.

🛠️ Key Data Cleaning Steps

Safely loaded CSV with correct encoding and delimiter detection

Fixed broken column names caused by tab separation

Standardized column names

Converted numeric columns (order_value, delivery_time)

Handled missing values using:

Median imputation for numerical fields

Default values for categorical fields

Removed duplicate records

✨ Feature Engineering

Delivery Speed Classification

Fast (≤ 30 mins)

Normal (31–45 mins)

Late (> 45 mins)

High Value Order Flag

Orders ≥ ₹500 marked as high value

📤 Output

Cleaned dataset saved as:
delivery_data_cleaned.csv

This file is ready for:

Exploratory Data Analysis (EDA)

Power BI dashboards

Tableau visualizations

Business insights & reporting

🧰 Tech Stack

Python

Pandas

VS Code

🎯 Learning Outcomes

Real-world CSV handling & debugging

Data cleaning best practices

Feature engineering for analytics

Preparing datasets for BI tools

📌 Part of

30 Days Data & Analytics Challenge
Week 3 – Data Cleaning & Preparation
