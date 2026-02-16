# Marketing Campaign Data Cleaning

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/pandas-2.0+-150458.svg)](https://pandas.pydata.org/)

## Overview
This project demonstrates an end-to-end data cleaning pipeline for a "messy" marketing campaign dataset. In real-world scenarios, data analysts and engineers spend the majority of their time cleaning data to ensure it is accurate and ready for generating insights. This repository transforms raw, inconsistent marketing data into a structured format suitable for business analysis.

## Cleaning Methods & Necessity

### 1. Header Standardization
* **Method**: Used `.str.strip()`, `.str.lower()`, and `.str.replace(' ', '_')` on the dataframe columns.
* **Necessity**: Raw columns contained leading/trailing spaces and inconsistent capitalization (e.g., `" Campaign_ID "`), which can cause errors during coding. Standardization ensures the columns are clean and programmatically accessible.

### 2. Currency & Numeric Transformation
* **Method**: Applied Regex to remove non-numeric characters like `$` and converted the `spend` column to numeric types using `pd.to_numeric`.
* **Necessity**: The presence of currency symbols prevents mathematical operations. Converting these to floats is essential for calculating sums or performing cost-per-click analysis.

### 3. Categorical Typo Resolution
* **Method**: Created a `cleanup_map` to unify variations of channel names, such as mapping `Facebok`, `Insta_gram`, and `Gogle` to their correct forms.
* **Necessity**: Marketing data often comes from different sources with manual entry errors. Unifying these ensures that all data for a single channel is aggregated correctly during analysis.

### 4. Mixed Boolean Unification
* **Method**: Used a mapping dictionary to convert diverse status indicators (`Yes`, `No`, `1`, `0`, `True`, `False`, `Y`) into a strict Boolean format.
* **Necessity**: Mixed types in a "status" column prevent binary filtering. Standardizing to `True/False` allows for efficient analysis of active vs. inactive campaigns.

### 5. Temporal Integrity & Date Parsing
* **Method**: Converted `start_date` and `end_date` to `datetime64` objects, using `errors='coerce'` to handle unparseable formats.
* **Necessity**: Dates stored as strings (objects) cannot be used for time-based operations or duration calculations.

### 6. Deduplication of Columns
* **Method**: Identified and removed duplicated columns, such as the redundant `clicks` column found in the raw dataset.
* **Necessity**: Duplicate columns cause ambiguity and can lead to incorrect calculations or errors when merging data.

### 7. Logical Integrity (Time Travel Correction)
* **Method**: Detected records where `end_date` occurred before `start_date` and applied a logical 30-day offset as a correction.
* **Necessity**: Logical errors in date ranges are common in messy data. Correcting these based on business assumptions (e.g., standard campaign lengths) maintains the data's reliability.

### 8. Outlier Management (IQR Method)
* **Method**: Utilized the Interquartile Range (IQR) to detect extreme values in `spend` and capped them at the upper limit ($Q3 + 3 \times IQR$).

* **Necessity**: Massive outliers can skew averages and distort the results of an analysis. Capping outliers ensures the data remains representative of typical campaign performance.

### 9. Semantic Feature Extraction
* **Method**: Used Regex to extract the `season` (e.g., Summer, Winter, BlackFriday) from the `campaign_name` string.
* **Necessity**: Often, valuable information is embedded within a string. Extracting it into a standalone column provides new dimensions for seasonal performance analysis.

## Key Tools
* **Python**: Primary language for data manipulation.
* **Pandas & NumPy**: Essential libraries for data cleaning and numerical operations.
* **Google Colab**: The development environment used for this project.

## Contact
* **Author**: Vishal Lakshmi Narayanan
* **Email**: lvishal1607@gmail.com
* **GitHub**: [@VishalLakshmiNarayanan](https://github.com/VishalLakshmiNarayanan)