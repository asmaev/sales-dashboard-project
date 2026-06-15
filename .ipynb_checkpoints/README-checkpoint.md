# 🛒 Sales Performance Dashboard

## Overview
End-to-end analysis of 4 years of US retail sales data (9,994 records) using the Superstore dataset.  
The goal: identify what's profitable, what's losing money, and where the business should focus.

## Key Findings
-  Technology is the most profitable category despite Furniture having similar sales volume
-  Tables sub-category lost **$64,000** — driven by aggressive discounting
-  High discounts (>30%) almost always result in negative profit
-  The West region leads in both sales and profit

## Tools Used
`Python` · `Pandas` · `Matplotlib` · `Seaborn` · `Jupyter Notebook`

## Project Structure
```
├── data/superstore.csv
├── notebooks/analysis.ipynb
├── visuals/
│   ├── 01_monthly_sales.png
│   ├── 02_category_performance.png
│   ├── 03_subcategory_profit.png
│   ├── 04_region_performance.png
│   └── 05_discount_vs_profit.png
```

## How to Run
```bash
git clone https://github.com/asmaev/sales-dashboard-project
cd sales-dashboard-project
pip install pandas matplotlib seaborn
jupyter notebook notebooks/analysis.ipynb
```

## Dataset
[Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)