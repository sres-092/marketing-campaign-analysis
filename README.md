# Marketing Campaign Analysis

Course-End Project - Applied Data Science with Python
IIT Delhi IHFC (Professional Certificate in GenAI, ML & Intelligent Automation)

## About
Exploratory data analysis (EDA) and hypothesis testing on a marketing dataset of 2,240 customers,
structured around the four Ps of marketing. The goal is to understand the factors that drive
customer acquisition and spending.

## Files
- `Marketing_Campaign_Analysis.ipynb` - the main Jupyter notebook (already executed, with all outputs and charts)
- `Marketing_Campaign_Analysis.html` - HTML version to view the notebook without Jupyter
- `marketing_data.csv` - the dataset
- `Data Dictionary - Response to marketing campaigns.xlsx` - field definitions

## How to run
Open the notebook in JupyterLab / Jupyter Notebook and run all cells:
```
jupyter lab Marketing_Campaign_Analysis.ipynb
```
Libraries used: numpy, pandas, matplotlib, seaborn, scipy

## What it covers
1. **Import & examine** - checking Dt_Customer and Income import correctly
2. **Cleaning & imputation** - fixing the text Income column, cleaning marital status (Alone/YOLO/Absurd), imputing missing income by education + marital-status group means
3. **Feature engineering** - total children, age, total spending, total purchases
4. **Distributions & outliers** - box plots, histograms, IQR-based outlier treatment
5. **Encoding** - ordinal (Education) + one-hot (Marital_Status, Country)
6. **Correlation heatmap**
7. **Hypothesis testing** - 4 hypotheses (older->in-store, kids->online, channel cannibalization, US vs rest)
8. **Visual analysis** - top/bottom products, age vs campaign acceptance, top country, kids vs spending, complainer education

## Key findings
- Income strongly drives spending and purchases
- Wine & Meat = top revenue products; Fruits & Sweets = lowest
- Customers without children spend much more than those with children
- No cannibalization between channels - store/web/catalog grow together
- The US does NOT significantly outperform the rest of the world in purchases
