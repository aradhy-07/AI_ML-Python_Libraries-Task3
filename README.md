# AI_ML-Python_Libraries-Task2
Introduction to Numpy,Pandas,Matplotlib
# Titanic Data Analysis

An exploratory data analysis (EDA) of the Titanic dataset (`891` passengers) using Python, Pandas, NumPy, and Matplotlib to uncover patterns in passenger demographics, ticket fares, and survival rates.

## Tools Used
* **Python** (Google Colab)
* **Pandas & NumPy** — Data cleaning and statistical analysis
* **Matplotlib** — Data visualization

## What Was Done
1. **Data Exploration:** Inspected dataset shape, columns, data types, and summary statistics.
2. **Data Cleaning:**
   * Filled missing `Age` values with the median age (`28`).
   * Filled missing `Embarked` values with the most frequent port.
   * Dropped the `Cabin` column due to excessive missing values (`77%`).
   * Verified there were no duplicate records.
3. **Feature Engineering & Statistics:** Created `AgeGroup` (`Child`, `Adult`, `Senior`) and `family_size` features, and calculated survival rates across gender, passenger class, and age groups.
4. **Visualizations:**
   * **Bar Plot:** Average Fare vs. Passenger Class
   * **Line Plot:** Survival Rate by Family Size
   * **Histogram:** Age Distribution of Passengers
   * **Scatter Plot:** Relationship Between Age and Fare
   * **Heatmap:** Correlation Matrix of numeric features

## Key Observations
1. **Most passengers did not survive:** Out of 891 passengers, only about **38%** survived, while **62%** did not.
2. **1st-class passengers had the best chance of survival:** Passengers in 1st class paid much higher ticket fares and survived at a much higher rate than those in 2nd and 3rd class.
3. **Most travelers were young adults:** The average passenger age was about **30 years** (median **28**), with most people in their 20s and 30s.
4. **Small families survived more often:** Passengers traveling with a small family (2–4 people) had a higher survival rate than those traveling alone or in very large families.
5. **Age did not affect ticket price:** There is almost no relationship between age and fare—most passengers of all ages paid under **100**, with only a few very expensive tickets around **512**.

## Files
* `Titanic_Data_Analysis.ipynb` — Complete Colab notebook with code, charts, and observations.
