# MBI908-Capstone
Predicting median weekly rents across NZ districts using Tenancy Services bond data
# Predicting Median Weekly Rents and Rental Growth Across New Zealand Districts

MBI908 Industry-based Capstone · Master of Business Informatics · Yoobee College of Creative Innovation
Student: Shieryl Zara Operana · Supervisor: Dr. Kirti Bhandari

## About the project
This project tests how accurately machine learning (random forest and XGBoost) can predict
median weekly rents across New Zealand districts, ranks districts by rent growth and stability,
and forecasts rents 12 and 24 months ahead. Results will be shared in a Power BI dashboard.

## Data
- Source: Tenancy Services rental bond data, detailed monthly by territorial authority (MBIE).
- Licence: Creative Commons Attribution 3.0 New Zealand (CC BY 3.0 NZ). Data credited to MBIE.
- Cleaned file: 4,362 rows, 66 districts, 67 months (January 2021 to July 2026), no missing values.

## Files
| File | Description |
|---|---|
| `Capstone Dataset.ipynb` | Google Colab notebook used to clean the raw bond data |
| `Cleaned Rental Bond 2021-2026.csv` | Cleaned dataset used for modelling |

## Cleaning steps
1. Loaded the raw file (26,850 rows).
2. Standardised column names and converted numbers and dates.
3. Removed 804 summary rows (negative location IDs, e.g. national totals).
4. Kept January 2021 to July 2026.
5. Cleaned district names (removed macrons) and removed duplicates.
6. Checked for missing months (e.g. Kaikoura District has 24 missing months).

## How to run
Open the notebook in Google Colab, update the `FOLDER` path to where the raw file is saved,
and run all cells. The raw file is never changed; the clean file is saved as a new file.
