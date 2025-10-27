# Titanic Dataset Exploratory Data Analysis (EDA)

## Overview

This repository contains my step-by-step Exploratory Data Analysis (EDA) for the Titanic passenger dataset as part of the Data Analyst Internship Task 5. The project includes data cleaning, visualization, and extraction of key insights to understand the main factors affecting survival on the Titanic.

## Contents

- Jupyter Notebook with all code, comments, and explanations
- PDF export of the notebook (report format)
- Example plots: histograms, boxplots, correlation heatmap, scatterplots, pairplots, barplots
- This README file summarizing the process and findings

## Steps Followed

1. **Data Loading:** Imported the Titanic dataset (`train.csv`) using pandas.
2. **Initial Exploration:** Used `.describe()`, `.info()`, and `.value_counts()` to understand the structure, distribution, and unique values.
3. **Data Cleaning:** Handled missing values and fixed data types as needed.
4. **Visualization & EDA:**
   - Plotted histograms for age and fare to check distributions.
   - Used a boxplot for fare to identify outliers.
   - Created pairplots and a correlation heatmap to identify relationships and multicollinearity.
   - Built a barplot to compare survival rates by sex.
5. **Observations & Insights:** Documented patterns and anomalies found in each visual.
6. **Summary:** Captured key patterns and recommended next steps for modeling.

## Key Findings

- Most passengers were aged 20–40. Very few elderly passengers.
- Fare distribution is right-skewed, with many low fares and rare, high-value outliers.
- Strongest factors associated with survival are gender (female much higher survival) and passenger class (higher class, higher survival).
- Fare and class show moderate inverse correlation.
- Some columns contain missing data that were imputed for analysis.

## How to View

- Open the Jupyter Notebook (`.ipynb`) in VS Code, JupyterLab, or online viewers.
- View the PDF report for a read-only summary with all code, plots, and explanations.

## Requirements

- Python 3.x
- pandas, matplotlib, seaborn, numpy (see `requirements.txt` if provided)

