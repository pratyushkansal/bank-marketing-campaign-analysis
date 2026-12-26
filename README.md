# Bank Marketing Campaign Analysis using Python

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the official UCI Bank Marketing Dataset. It studies customer profiles, campaign behaviour, communication methods and term-deposit subscription outcomes.

The project follows a beginner-friendly Pandas, descriptive statistics and data visualisation workflow aligned with the instructor's EDA material.

## Business Problem

A bank wants to improve its direct marketing campaign for term deposits. This analysis investigates:

- The overall subscription rate
- Customer segments with different observed response rates
- Account balance and campaign-contact patterns
- Communication methods and monthly response
- Previous campaign history
- Unusual values and data-quality issues

## Dataset

- **Dataset:** UCI Bank Marketing Dataset
- **Source:** UCI Machine Learning Repository
- **Source link:** https://archive.ics.uci.edu/dataset/222/bank+marketing
- **File:** `Bank_Marketing_Dataset.csv`
- **Original records:** 45,211

The dataset contains customer, financial, communication and campaign-history variables. The target variable `y` records whether a customer subscribed to a term deposit.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## EDA Workflow

The notebook follows this workflow:

1. Load the dataset using Pandas.
2. Inspect rows, columns and data types.
3. Create a data dictionary.
4. Check missing values, duplicate rows and unknown categories.
5. Analyse the target variable.
6. Calculate descriptive statistics.
7. Study numerical distributions using histograms and box plots.
8. Analyse customer segments using group subscription rates.
9. Analyse communication methods, campaign contacts and monthly patterns.
10. Study previous campaign outcomes.
11. Analyse Q-to-Q and C-to-Q relationships.
12. Review numerical correlations using a heatmap.
13. Document business insights and limitations.

## Cleaning Decisions

The dataset does not contain blank missing values in the main fields. Values recorded as `unknown` are retained because removing them silently could change group percentages and the overall subscription rate.

No rows are removed in the notebook. Any chart grouping used for readability does not alter the original dataset.

## Important Duration Limitation

Call duration is observed during or after the call. It can be useful for post-call analysis and quality monitoring, but it should not be treated as a clean pre-call targeting variable or presented as a causal reason for subscription.

## Visualisations

The notebook includes:

- Subscription outcome count plot
- Histograms for age, balance and duration
- Box plots for age, balance and campaign contacts
- Bar charts for job, education, marital status and contact method
- Age-group subscription-rate chart
- Monthly subscription-rate trend
- Previous campaign outcome charts
- Scatter plots for age versus balance and campaign contacts versus duration
- Numerical correlation heatmap

## Project Files

```text
Bank_Marketing_Project_Deliverables/
│
├── Bank_Marketing_Campaign_Analysis.ipynb
├── Bank_Marketing_Dataset.csv
├── DATASET_REFERENCE.md
├── README.md
├── Bank_Marketing_Campaign_EDA_Report.pdf
├── Bank_Marketing_Campaign_EDA_Report.docx
├── Bank_Marketing_Campaign_Presentation.pptx
├── Resume_Ready_Project_Description.md
└── CONTENTS.md
```

## How to Run

1. Open `Bank_Marketing_Campaign_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
2. Keep `Bank_Marketing_Dataset.csv` in the same folder.
3. Run the notebook cells from top to bottom.
4. Review the generated tables and charts.
5. Use only the executed outputs when discussing findings.

## Limitations

- The analysis identifies associations rather than causation.
- Unknown categories may represent unavailable information.
- The dataset records campaign contacts and should not automatically be interpreted as a perfect unique-customer history.
- Results may not generalise to every bank, campaign or time period.
- Call duration has a timing-related leakage limitation for pre-call targeting.

## Author

Student EDA Project

