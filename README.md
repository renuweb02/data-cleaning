# Cafe Sales Data Cleaning Project

## Project Overview
This project focuses on cleaning and exploring a dirty Cafe Sales dataset using Python.

## Dataset
The dataset contains 10,000 transactions and 8 columns, including:
- Transaction ID
- Item
- Quantity
- Price Per Unit
- Total Spent
- Payment Method
- Location
- Transaction Date

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning
- Inspected dataset structure and data types.
- Checked missing values and invalid entries.
- Cleaned text values and column names.
- Handled missing and inconsistent values.
- Checked duplicate records.
- Calculated missing Total Spent values using Quantity and Price Per Unit where applicable.

## Exploratory Data Analysis
Created visualizations to explore cafe sales data, including item counts and numerical data distributions.

## Project Files
- `clean cafe.ipynb` — Jupyter Notebook containing the cleaning and analysis.
- `dirty_cafe_sales.csv` — Original dataset.
- `cleaned_data_cafe.csv` — Cleaned dataset.
- `README.md` — Project documentation.

## How to Run
1. Download or clone this repository.
2. Install the required libraries.
3. Open `clean cafe.ipynb` in Jupyter Notebook or VS Code.
4. Run the notebook cells.

## Note
Missing transaction dates are not fabricated. Data cleaning and imputation decisions are documented in the notebook.