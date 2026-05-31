# 🏠 House Price Prediction Project

A complete Exploratory Data Analysis (EDA) and Feature Engineering project on real estate data to understand and predict house prices.

---

## 📁 Project Structure

```
House_Price_Prediction/
│
├── data/
│   └── house_data.xlsx          # Raw dataset (2919 rows, 12 columns)
│
├── notebooks/
│   └── House_Price_EDA.ipynb    # Main Jupyter Notebook
│
├── charts/
│   ├── house_age.png
│   ├── overall_cond.png
│   ├── lotarea.png
│   ├── basement.png
│   ├── histogram.png
│   ├── heatmap.png
│   ├── boxplot.png
│   ├── remodel.png
│   ├── pairplot.png
│   ├── mszoning.png
│   ├── bldgtype.png
│   ├── lotconfig.png
│   └── exterior.png
│
├── House_Price_Project_Report.docx  # Full project report
└── README.md                        # This file
```

---

## 📊 Dataset Description

| Column | Type | Description |
|--------|------|-------------|
| Id | Numerical | Unique identifier for each house |
| MSSubClass | Numerical | Type of dwelling involved in the sale |
| MSZoning | Categorical | General zoning classification |
| LotArea | Numerical | Lot size in square feet |
| LotConfig | Categorical | Configuration of the lot |
| BldgType | Categorical | Type of dwelling |
| OverallCond | Numerical | Overall condition rating (1-10) |
| YearBuilt | Numerical | Original construction year |
| YearRemodAdd | Numerical | Year of remodeling |
| Exterior1st | Categorical | Exterior covering on the house |
| BsmtFinSF2 | Numerical | Type 2 finished basement sq ft |
| TotalBsmtSF | Numerical | Total basement area in sq ft |
| SalePrice | Numerical | Target variable - property sale price |

---

## 🛠️ Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split
```

---

## ✅ Tasks Completed

### Task 1: Basic Data Exploration
- [x] Imported all necessary libraries
- [x] Displayed all columns of the DataFrame
- [x] Read data and displayed first 100 rows
- [x] Provided column insights (numerical vs categorical)

### Task 2: Data Cleaning and Analysis
- [x] Q1 - Checked for missing values
- [x] Q2 - Identified features with NaN values
- [x] Q3 - Calculated mean sale price for missing/present data
- [x] Q4 - Counted numerical features (8 numerical columns)
- [x] Q5 - Printed first five rows of numerical values
- [x] Q6 - Compared year features (HouseAge, RemodAge) with SalePrice
- [x] Q7 - Analyzed discrete variables vs SalePrice (boxplots)
- [x] Q8 - Analyzed continuous variables vs SalePrice (scatter plots)
- [x] Q9 - Created histograms for continuous variables
- [x] Q10 - Applied logarithmic transformation to SalePrice

### Task 3: Feature Engineering and Advanced Analysis
- [x] Q1 - Found outliers using boxplots
- [x] Q2 - Analyzed categorical features vs SalePrice
- [x] Q3 - Computed correlation heatmap for numerical features
- [x] Q4 - Visualized continuous features vs SalePrice (pairplot)
- [x] Q5 - Feature Engineering:
  - [x] Handled missing values (mean/mode imputation)
  - [x] Encoded categorical variables (One-Hot Encoding)
  - [x] Scaled numerical variables (StandardScaler)
  - [x] Created temporal features (HouseAge, RemodAge)

### Advanced Questions
- [x] Q11 - Location influence on house price
- [x] Q12 - Overall condition impact on sale price
- [x] Q13 - Basement presence effect on house price
- [x] Q14 - Remodeling influence on property value
- [x] Q15 - Prediction using only categorical features

---

## 🔍 Key Findings

| Finding | Detail |
|---------|--------|
| Strongest Predictor | TotalBsmtSF (correlation = 0.61) |
| Best Zone | FV - Floating Village (avg Rs.214,014) |
| Best Lot Config | CulDSac (avg Rs.223,854) |
| Best Building Type | 1Fam - Single Family (highest prices) |
| Basement Impact | Houses with basement sell 73% higher |
| Model Accuracy | 25% using only categorical features |
| Price Range | Rs.34,900 to Rs.755,000 |
| Mean Sale Price | Rs.180,921 |

---

## 🧹 Missing Value Treatment

| Column | Missing Count | Treatment |
|--------|--------------|-----------|
| MSZoning | 4 | Filled with mode (RL) |
| Exterior1st | 1 | Filled with mode (VinylSd) |
| BsmtFinSF2 | 1 | Filled with mean (49.58) |
| TotalBsmtSF | 1 | Filled with mean (1051.78) |
| SalePrice | 1459 | Split into test dataset |

---

## ⚙️ Feature Engineering Steps

### 1. New Features Created
```python
# House Age
train['HouseAge'] = 2010 - train['YearBuilt']

# Remodel Age
train['RemodAge'] = 2010 - train['YearRemodAdd']

# Log Transformation
train['Log_SalePrice'] = np.log(train['SalePrice'])

# Basement Presence
train['HasBasement'] = train['TotalBsmtSF'].apply(lambda x: 'Yes' if x > 0 else 'No')
```

### 2. One-Hot Encoding
```python
train_encoded = pd.get_dummies(train, columns=['MSZoning', 'LotConfig', 'BldgType', 'Exterior1st'])
# Columns increased from 12 → 40
```

### 3. Standard Scaling
```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
train_encoded[numerical_cols] = scaler.fit_transform(train_encoded[numerical_cols])
```

---

## 🤖 Model Building

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split

X = train_encoded[cat_cols]
y = train_encoded['SalePrice']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = LinearRegression()
model.fit(X_train, y_train)

score = model.score(X_test, y_test)
# Score: 0.25 (25% accuracy with categorical features only)
```

---

## 📈 Visualizations Summary

| Chart | Type | Key Insight |
|-------|------|-------------|
| House Age vs SalePrice | Scatter | Newer houses = Higher prices |
| OverallCond vs SalePrice | Box Plot | Condition 9 has highest prices |
| LotArea vs SalePrice | Scatter | Weak positive relationship |
| TotalBsmtSF vs SalePrice | Scatter | Strong positive relationship (0.61) |
| SalePrice Distribution | Histogram | Right-skewed distribution |
| Log SalePrice | Histogram | Normal bell-shaped distribution |
| Correlation Heatmap | Heatmap | TotalBsmtSF most correlated |
| MSZoning vs SalePrice | Box Plot | FV zone has highest prices |
| BldgType vs SalePrice | Box Plot | 1Fam has highest prices |
| LotConfig vs SalePrice | Box Plot | CulDSac has highest prices |
| Remodeling Year vs Price | Line Chart | Recent remodels = Higher prices |
| Feature Pair Plot | Pair Plot | TotalBsmtSF clearest trend |

---

## 🚀 How to Run

1. **Clone or download the project**
2. **Install required libraries:**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn python-docx
```
3. **Open Jupyter Notebook:**
```bash
jupyter notebook House_Price_EDA.ipynb
```
4. **Run all cells from top to bottom**

---

## 📝 Conclusion

This project successfully analyzed 2,919 house records to understand the key drivers of house prices. The analysis revealed that:

- **TotalBsmtSF** is the strongest predictor of sale price
- **Location** (zoning and lot configuration) significantly impacts prices
- **Age and renovation** year strongly influence property value
- **Basement presence** adds approximately 73% to house value
- **Categorical features alone** are insufficient for accurate prediction (25% accuracy)

Future improvements could include using **Random Forest**, **Gradient Boosting**, or **XGBoost** models with all features for significantly better prediction accuracy.

---

## 👤 Author

**Shanmugavel**
*Data Analysis Project - May 2026*

---

> *"The goal is to turn data into information, and information into insight."*
> — Carly Fiorina
