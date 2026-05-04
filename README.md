# Australia Cost of Living Analysis: CPI, City Inflation, and Wage Growth
Author: Tin Trung Nguyen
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
- Australian Bureau of Statistics. (2026). *Consumer Price Index, Australia*.  
  https://www.abs.gov.au/statistics/economy/price-indexes-and-inflation/consumer-price-index-australia/latest-release

- Australian Bureau of Statistics. (2026). *Wage Price Index, Australia*.  
  https://www.abs.gov.au/statistics/economy/price-indexes-and-inflation/wage-price-index-australia/latest-release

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
│   └── 06_wages_vs_inflation.ipynb
│   
│
├── assets/
│   └── figures/
│       ├── cpi/
│       ├── detailed_expenses/
│       ├── cities/
│       └── wages/
│
├── README.md
└── .gitignore
```

## Key Findings

This project analysed recent cost-of-living pressure in Australia using CPI and Wage Price Index data from the Australian Bureau of Statistics.

### 1. Inflation pressure was not evenly spread across CPI categories

The broad CPI analysis showed that the headline inflation rate does not fully explain how different spending categories changed.

In March 2026, overall annual inflation was 4.6%. However, several categories were rising faster than the overall CPI rate:

| Category | Annual inflation |
|---|---:|
| Transport | 8.9% |
| Clothing and footwear | 7.1% |
| Housing | 6.5% |
| Education | 4.8% |
| All groups CPI | 4.6% |

Transport had the highest latest annual inflation, but it was also the most volatile category. It moved from negative annual inflation earlier in the period to the highest inflation rate by March 2026.

Housing was one of the most important findings because it rose strongly from 2.1% in April 2025 to 6.5% in March 2026. This suggests that housing became a stronger source of cost-of-living pressure over the period.

Food and non-alcoholic beverages were more stable, staying close to 3%. This means food prices were still rising, but not as sharply as housing or transport.

---

### 2. Some categories were consistently high across the period

The latest inflation ranking and the average inflation ranking showed slightly different patterns.

Transport had the highest inflation in the latest month, but it was not the highest category on average because it was negative earlier in the period.

Across the available annual-change period, the categories with the highest average annual inflation were:

| Category | Average annual inflation |
|---|---:|
| Education | 5.30% |
| Alcohol and tobacco | 5.18% |
| Housing | 4.71% |
| All groups CPI | 3.28% |

This shows that education, alcohol and tobacco, and housing were more consistently elevated, while transport became a major pressure point later in the period.

---

### 3. Detailed expenses showed that electricity and fuel had the sharpest recent increases

The detailed CPI analysis showed that some specific household expenses increased much faster than the broad CPI categories suggest.

In March 2026, the fastest-rising detailed expenses included:

| Detailed expense | Annual inflation |
|---|---:|
| Electricity | 25.4% |
| Automotive fuel | 24.2% |
| Accessories | 18.6% |
| Accessories and clothing services | 17.2% |
| Utilities | 16.8% |
| Lamb and goat | 15.5% |
| Beef and veal | 11.8% |
| Tobacco | 11.2% |
| Coffee, tea and cocoa | 10.7% |

This shows that the strongest detailed price increases were concentrated in electricity, automotive fuel, utilities, selected clothing-related categories, and some food items.

The contribution analysis showed a different perspective. The largest contributors to the overall CPI index were Housing, Food and non-alcoholic beverages, Recreation and culture, and Transport. This means the fastest-rising expenses were not always the largest contributors to overall CPI.

Overall, the detailed CPI analysis adds depth to the project by showing which specific expenses sit underneath the broader inflation categories.

---

### 4. Inflation differed across Australian capital cities

The city comparison showed that inflation pressure varied by location.

In March 2026, Hobart had the highest overall annual inflation at 5.1%, followed by Adelaide at 4.9% and Brisbane at 4.7%. Darwin and Canberra had the lowest overall inflation, both at 4.2%.

Melbourne recorded annual inflation of 4.6%, placing it in the middle of the capital city ranking. It was equal to Perth, slightly below Hobart, Adelaide, and Brisbane, and above Darwin, and Canberra.

| City | Overall annual inflation |
|---|---:|
| Hobart | 5.1% |
| Adelaide | 4.9% |
| Brisbane | 4.7% |
| Melbourne | 4.6% |
| Perth | 4.6% |
| Darwin | 4.2% |
| Canberra | 4.2% |

Across the available period, Brisbane had the highest average annual inflation at 4.23%, followed by Perth at 3.97%. Melbourne’s average was 2.83%, which was one of the lower averages among the capital cities.

---

### 5. Melbourne’s inflation pressure was strongest in transport and housing

For Melbourne, the highest major CPI category in March 2026 was Transport at 9.8%, followed by Housing at 5.9% and Education at 4.8%.

Food inflation in Melbourne was lower at 3.2%, meaning food was not the main source of city-level inflation pressure in the latest period.

| Melbourne category | Annual inflation |
|---|---:|
| Transport | 9.8% |
| Housing | 5.9% |
| Education | 4.8% |
| All groups CPI | 4.6% |
| Insurance and financial services | 3.6% |
| Health | 3.4% |
| Food and non-alcoholic beverages | 3.2% |

This suggests that Melbourne’s recent inflation pressure was mainly driven by transport and housing rather than food.

---

### 6. Housing and transport were major pressure points across cities

The city-level category comparison showed that transport and housing were high across many capital cities.

Transport inflation was especially high in:

| City | Transport inflation |
|---|---:|
| Adelaide | 10.9% |
| Perth | 10.4% |
| Melbourne | 9.8% |
| Hobart | 9.6% |

Housing inflation was also consistently high across several cities:

| City | Housing inflation |
|---|---:|
| Brisbane | 7.7% |
| Adelaide | 6.7% |
| Perth | 6.7% |
| Sydney | 6.6% |
| Melbourne | 5.9% |

This shows that inflation pressure was not only different across categories, but also different across locations.

---

### 7. Wage growth started above inflation but was overtaken by CPI inflation

The wage comparison showed that wage growth became weaker relative to inflation across the overlapping period.

National wage growth stayed flat at 3.4% from 2025Q2 to 2025Q4. Over the same period, quarterly averaged CPI annual inflation increased from 2.13% to 3.67%.

| Quarter | Wage growth | CPI inflation | Real wage gap |
|---|---:|---:|---:|
| 2025Q2 | 3.4% | 2.13% | 1.27 pp |
| 2025Q3 | 3.4% | 3.27% | 0.13 pp |
| 2025Q4 | 3.4% | 3.67% | -0.27 pp |

The real wage gap moved from positive to negative. This means wages were initially growing faster than inflation, but by 2025Q4 inflation had slightly overtaken wage growth.

Because CPI is monthly and WPI is quarterly, this comparison uses quarterly averaged CPI annual inflation and should be interpreted as a recent-period comparison.

---

### 8. Public sector wage growth was stronger than private sector wage growth

Sector-level wage results showed that public sector wage growth was higher than private sector wage growth in the latest period.

In December 2025:

| Sector | Annual wage growth |
|---|---:|
| Public sector | 3.9% |
| Private and public combined | 3.4% |
| Private sector | 3.3% |

This suggests that public sector wage growth was pulling the combined national wage figure upward, while private sector wage growth remained slightly weaker.

---

### 9. Wage growth differed across states and territories

State-level wage growth was not evenly distributed across Australia.

In the latest period, Western Australia had the highest annual wage growth at 4.1%, followed by New South Wales and the Australian Capital Territory at 3.7%.

The Northern Territory had the lowest wage growth at 2.2%. Victoria recorded 3.2%, which was below the national average of 3.4%.

| State / Territory | Annual wage growth |
|---|---:|
| Western Australia | 4.1% |
| New South Wales | 3.7% |
| Australian Capital Territory | 3.7% |
| Australia | 3.4% |
| Victoria | 3.2% |
| Northern Territory | 2.2% |

Victoria’s wage growth was generally close to the national trend, but it was slightly weaker in the latest quarter.

---

## Overall Conclusion

The analysis shows that Australia’s cost-of-living pressure was not evenly distributed across categories, cities, or wage groups.

The headline CPI rate was 4.6% in March 2026, but categories such as transport, housing, clothing and footwear, and education were rising faster than the overall rate. Housing was one of the most important pressure points because it increased strongly over the period and represents a major household expense.

City-level analysis showed that inflation also varied by location. Melbourne’s overall inflation was around the middle of the capital city ranking, but transport and housing were still strong pressure points in Melbourne.

The wage analysis showed that national wage growth did not fully keep up with inflation by the end of 2025. Wage growth stayed flat at 3.4%, while CPI inflation increased across the overlapping quarters. By 2025Q4, inflation slightly exceeded wage growth, producing a negative real wage gap.

Overall, the project suggests that recent cost-of-living pressure was shaped by three main factors:

1. Specific high-inflation categories, especially transport and housing
2. Location-based differences across capital cities
3. Wage growth that became weaker relative to rising inflation

## Example Visualisations

### Annual CPI Inflation by Category

![Annual CPI Inflation by Category](assets/figures/cpi/latest_annual_inflation_by_category.png)

### City Inflation Heatmap

![City Inflation Heatmap](assets/figures/cities/city_major_category_heatmap.png)

### Wage Growth vs CPI Inflation   

![Wage Growth vs CPI Inflation](assets/figures/wages/wage_growth_vs_cpi_inflation.png)

## Limitations

This analysis focuses on recent ABS CPI and Wage Price Index data, so the findings should be interpreted as a recent-period analysis rather than a long-term historical study.

The wage comparison uses quarterly averaged CPI inflation because CPI is monthly while Wage Price Index data is quarterly. This allows comparison by quarter, but it is still an approximation.

The project is descriptive and exploratory. It identifies patterns and relationships in the data but does not attempt to prove direct economic causation.

## Dependencies

This project uses Python and the following libraries:

```text
pandas
numpy
matplotlib
seaborn
openpyxl
jupyter
notebook
```

## How to Run

Run the notebooks in order:
- Install the required dependencies
- data_collection.ipynb
- data_cleaning.ipynb
- cpi_core_analysis.ipynb
- detailed_expense_analysis.ipynb
- city_comparison.ipynb
- wages_inflation.ipynb