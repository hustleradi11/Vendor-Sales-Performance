# Vendor Performance Analysis

Python analysis of a liquor-distribution dataset to find which vendors and brands drive sales and profit, which tie up capital in slow-moving stock, and how vendor profitability compares statistically.

**Dashboard preview**

![Vendor Performance Dashboard](images/Vendor_Performance_Dashboard.png)

> *Full interactive-style summary dashboard built with Matplotlib + Seaborn*

## Key Findings

- **65.7%** of purchase dollars come from just the **top 10 vendors** (heavy supplier concentration)
- **$2.71M** of capital is tied up in unsold inventory
- Average unit price drops from **$39.07** (small orders) to **$10.78** (large orders)
- Lower-selling product lines earn higher margins (**41.6%** vs **31.2%** for top sellers) — statistically significant (Welch t-test, p < 0.001)
- Overall: **$134.1M** gross profit on **$441.4M** sales (**30.4%** margin)

## Dataset

`vendor_sales_summary.csv` holds **10,692 vendor–brand rows** (after cleaning: 8,564 rows, 118 vendors) with purchase/sales dollars & quantities, freight, excise, GrossProfit, ProfitMargin, StockTurnover, etc.

Built by joining the raw `purchases`, `sales`, `purchase_prices` and `vendor_invoice` tables (see `Exploratory Data Analysis.ipynb`).

## Questions Answered

1. Which vendors contribute most to total purchase dollars?
2. Does bulk buying reduce unit price?
3. Which vendors have low inventory turnover (excess stock)?
4. How much capital is locked in unsold inventory per vendor?
5. How do profit margins compare between top 25% and bottom 25% by sales? (with 95% CIs + Welch t-test)

## Files

| File | Purpose |
|------|---------|
| `Vendor Performance Analysis.ipynb` | Main analysis + all charts |
| `Exploratory Data Analysis.ipynb` | How the summary table was built from the raw DB |
| `vendor_sales_summary.csv` | Cleaned summary table used for analysis |
| `images/Vendor_Performance_Dashboard.png` | High-resolution dashboard image |
| `requirements.txt` | Python dependencies |

> **Note:** The EDA notebook reads from a local SQLite database (`inventory.db`) that is too large for GitHub and is not included. The main analysis notebook only needs the CSV.

## How to run

```bash
git clone https://github.com/hustleradi11/Vendor-Sales-Performance.git
cd Vendor-Sales-Performance
pip install -r requirements.txt
jupyter notebook "Vendor Performance Analysis.ipynb"
```

## Tech Stack

**Python** · **SQL (SQLite)** · **Pandas** · **NumPy** · **Matplotlib** · **Seaborn** · **SciPy** · **Jupyter Notebook**

---

*Open to Data Analyst / Business Intelligence opportunities. Feedback welcome!*