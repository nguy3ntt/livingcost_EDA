# Australia Cost of Living Analysis: CPI, City Inflation, and Wage Growth

## Project Overview

This project analyses cost-of-living pressure in Australia using official public datasets from the Australian Bureau of Statistics (ABS).

The project focuses on three main areas:

1. Broad inflation trends across major CPI categories
2. Detailed cost increases across specific household expenses
3. Wage growth compared with inflation, including national and state-level wage trends

The goal is to understand which spending categories contributed most to cost-of-living pressure, how inflation differs across Australian capital cities, and whether wages have kept up with rising prices.

This project is designed as a data analysis and visual storytelling portfolio project using Python, pandas, and data visualisation tools.

---

## Research Questions

This project focuses on the following questions:

1. Which CPI categories have increased the most in Australia?
2. Which detailed expenses, such as rents, electricity, fuel, and food, contributed most to cost-of-living pressure?
3. How does inflation differ across Australian capital cities?
4. Have wages kept up with inflation?
5. How does wage growth differ across Australian states?

---

## Datasets

This project uses five official ABS spreadsheets.

### 1. CPI Table 2: Broad CPI Groups

**File:** `640102.xlsx`

This dataset contains CPI index values for broad expenditure groups using the weighted average of eight capital cities.

It is used to analyse major cost-of-living categories such as:

- Food and non-alcoholic beverages
- Housing
- Transport
- Health
- Education
- Recreation and culture
- Insurance and financial services

This dataset supports the core CPI trend analysis.

---

### 2. CPI Table 3: Detailed CPI Expenditure Classes

**File:** `640103.xlsx`

This dataset contains more detailed CPI categories, including sub-groups and expenditure classes.

It is used to analyse specific household expenses such as:

- Rents
- Electricity
- Gas and other household fuels
- Automotive fuel
- Bread, cereals, meat, dairy, fruit, and vegetables
- Insurance
- Medical and hospital services

This dataset supports the detailed expense analysis.

---

### 3. CPI Table 11: Annual Percentage Change by Capital City

**File:** `6401011.xlsx`

This dataset contains annual CPI percentage changes by Australian capital city.

It is used to compare inflation pressure across cities, including:

- Sydney
- Melbourne
- Brisbane
- Adelaide
- Perth
- Hobart
- Darwin
- Canberra

This dataset supports the city comparison analysis, with a focus on how Melbourne compares with other capital cities.

---

### 4. Wage Price Index Table 1: National Wage Index

**File:** `634501.xlsx`

This dataset contains national Wage Price Index values.

It is used to compare wage growth against CPI growth and identify periods where inflation grew faster than wages.

This dataset supports the wages vs inflation analysis.

---

### 5. Wage Price Index Table 2b: Wage Index by State

**File:** `634502b.xlsx`

This dataset contains Wage Price Index values by Australian state and territory.

It is used to compare wage growth across states and investigate how Victoria’s wage growth compares with other regions.

This dataset supports the state-level wage comparison analysis.

---

## Project Structure

```text
australia-cost-of-living-analysis/
│
├── data/
│   ├── raw/
│   │   ├── 640102.xlsx
│   │   ├── 640103.xlsx
│   │   ├── 6401011.xlsx
│   │   ├── 634501.xlsx
│   │   └── 634502b.xlsx
│   │
│   └── cleaned/
│       ├── cpi_groups_cleaned.csv
│       ├── cpi_expenditure_cleaned.csv
│       ├── city_inflation_cleaned.csv
│       ├── wages_national_cleaned.csv
│       └── wages_state_cleaned.csv
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_cpi_core_analysis.ipynb
│   ├── 04_detailed_expense_analysis.ipynb
│   ├── 05_city_comparison.ipynb
│   ├── 06_wages_vs_inflation.ipynb
│   └── 07_final_summary.ipynb
│
├── assets/
│   └── figures/
│       ├── cpi/
│       ├── detailed_expenses/
│       ├── cities/
│       └── wages/
│
├── README.md
├── requirements.txt
└── .gitignore