# Google Play Store – Exploratory Data Analysis and Feature Engineering

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA), data cleaning, and feature engineering on the Google Play Store dataset using Python.

The main objective is to understand application details such as ratings, reviews, installs, prices, sizes, and categories. New meaningful features are created to improve the usefulness of the dataset for further analysis.

## 2. Dataset Information

- **Dataset Name:** Google Play Store Dataset
- **Source:** [Google Play Store Dataset – GitHub](https://github.com/krishnaik06/playstore-Dataset)
- **File Name:** `googleplaystore.csv`
- **Format:** CSV
- **Library Used:** Pandas

The dataset contains information about Android applications available on the Google Play Store.

### Important Attributes

| Attribute | Description |
|---|---|
| App | Application name |
| Category | Application category |
| Rating | Average user rating |
| Reviews | Number of user reviews |
| Size | Application size |
| Installs | Number of installations |
| Type | Free or Paid |
| Price | Application price |
| Content Rating | Age suitability |
| Genres | Application genre |
| Last Updated | Last update date |
| Android Ver | Required Android version |

## 3. Objectives

- Understand the dataset and its attributes.
- Identify and handle missing values.
- Detect and remove duplicate records where appropriate.
- Correct data types and inconsistent values.
- Perform univariate, bivariate and multivariate analysis.
- Create meaningful visualizations.
- Generate at least 10 engineered features.
- Save the cleaned and transformed dataset.

## 4. Technologies and Libraries Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn (where required)

## 5. Project Methodology

### Task 1: Dataset Understanding

- Loaded the Google Play Store dataset using Pandas.
- Checked the number of rows and columns.
- Examined column names and data types.
- Viewed sample records and memory usage.

### Task 2: Data Cleaning

- Identified missing values.
- Checked and handled duplicate records.
- Converted numerical columns into suitable data types.
- Checked inconsistent and invalid values.
- Examined outliers.

### Task 3: Exploratory Data Analysis

- Performed descriptive statistical analysis.
- Studied application ratings, reviews, installs and prices.
- Analyzed application categories and popularity.
- Created visualizations using Matplotlib and Seaborn.
- Identified important patterns and observations.

### Task 4: Feature Engineering

The following meaningful features were created:

| Engineered Feature | Description |
|---|---|
| Size_MB | Converts application size into MB |
| Log_Reviews | Log-transformed review count |
| Log_Installs | Log-transformed install count |
| Price_Category | Classifies apps as Free, Paid or Unknown |
| Popularity | Groups apps based on installations |
| Rating_Category | Groups apps based on ratings |
| Review_Ratio | Ratio of reviews to installs |
| Update_Year | Extracts the last update year |
| Update_Month | Extracts the last update month |
| Size_Category | Groups apps based on size |
| Category_App_Count | Number of applications in each category |

These features help analyze application size, popularity, user engagement, pricing and update patterns.

### Task 5: Final Analysis and Documentation

- Compared original and final dataset dimensions.
- Validated engineered features and data types.
- Checked missing values in the processed dataset.
- Saved the final feature-engineered dataset as a CSV file.
- Documented findings, assumptions and limitations.

## 6. Key Findings

The analysis helps understand:

- Distribution of application ratings.
- Popularity of applications based on installations.
- Differences between free and paid applications.
- Relationship between reviews and installations.
- Application size and category patterns.
- Application update trends.

The exact numerical findings are available in the Jupyter Notebook.

## 7. Repository Structure
MaithiliTChowta-0683-CI-2026-27_3C/
│
├── EDA_Feature_Engineering.ipynb
├── googleplaystore.csv
├── processed_googleplaystore.csv
└── README.md
```

## 8. How to Run the Project

1. Clone or
