# Honey Bee Colonies — Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on honey bee colony data in the United States.
The goal is to analyze colony losses across states, quarters, and years, handle missing values,
apply feature engineering, and summarize key insights.

---

## Dataset
- **Source:** Kaggle – Save the Honey Bees  
  https://www.kaggle.com/datasets/m000sey/save-the-honey-bees
- **Description:**  
  The dataset contains information about honey bee colonies, including total colonies,
  lost colonies, loss percentages, seasonal data (quarters), and potential causes
  such as varroa mites, diseases, and pesticides.

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Dataset overview (shape, data types, descriptive statistics)
- Analysis of missing values
- Distribution analysis of colony losses
- Trend analysis by year
- Seasonal analysis by quarter
- State-level comparison
- Correlation analysis of numerical features

### 2. Data Cleaning
- Removal of duplicate rows
- Handling missing values
- Fixing data types for categorical and numerical columns

### 3. Feature Engineering
The following new features were created:
- **net_change:** added + renovated − lost colonies
- **loss_rate_from_counts:** lost colonies normalized by total colonies
- **total_known_causes:** sum of reported loss causes
- **high_loss_flag:** indicator for high-loss cases (top 25%)

---

## Key Insights
- Bee colony loss rates vary significantly across years.
- Seasonal differences are observed between quarters.
- Some states consistently show higher average loss rates.
- High-loss cases differ in average cause patterns compared to normal-loss cases.

---

## Tools & Libraries
- Python
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

---

## Files in This Repository
- **bees_EDA.ipynb** — main analysis notebook

---

## Author
Ruzanna Barseghyan
