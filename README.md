# Vendor Performance Analysis

Python analysis of a liquor-distribution dataset to find which vendors and brands drive sales and profit, which tie up capital in slow-moving stock, and how vendor profitability compares statistically.

## Dataset

`vendor_sales_summary.csv` holds **10,692 vendor–brand rows** (126 vendors, 10,663 brands) with 18 columns, including purchase and sales dollars and quantities, freight and excise cost, `GrossProfit`, `ProfitMargin`, `StockTurnover` and `SalestoPurchaseRatio`.

It was built by joining the raw `purchases`, `sales`, `purchase_prices` and `vendor_invoice` tables, as shown in `Exploratory Data Analysis.ipynb`.

## Key facts from the data

- **126 vendors** generate about **$451.6M in sales** on **$321.9M of purchases**, a gross profit of about **$129.7M**.
- The **top 10 vendors account for about 66% of purchase dollars** (65.7% after filtering to profitable rows). Diageo North America is the largest, at 16.3% of purchases.
- **About 59% of vendor–brand rows have stock turnover below 1**, meaning they sold less than they bought.
- **2,127 vendor–brand rows have a negative gross profit**, and 178 had no sales at all.

## Questions answered in `Vendor Performance Analysis.ipynb`

1. Which vendors contribute most to total purchase dollars?
2. Does bulk buying reduce unit price, and what is the best purchase volume?
3. Which vendors have low inventory turnover (excess stock)?
4. How much capital is locked in unsold inventory per vendor?
5. How do profit margins compare between the top 25% and bottom 25% of vendor–brand rows by sales, with 95% confidence intervals and a Welch t-test? Result: low-sales rows earn higher margins (about 41.6% vs. 31.2%), a significant difference.

## Files

| File | Purpose |
|---|---|
| `Vendor Performance Analysis.ipynb` | Main analysis. Runs end to end from the CSV, with charts saved in the notebook |
| `Exploratory Data Analysis.ipynb` | How the summary table was built from the raw database tables |
| `vendor_sales_summary.csv` | The cleaned summary table used for analysis |
| `requirements.txt` | Python dependencies |

> **Note on the EDA notebook:** it reads from a local SQLite database (`inventory.db`) holding the raw tables. That file is too large for GitHub and is not included, so this notebook is for reading, not re-running. The main analysis notebook only needs the CSV.

## How to run

```bash
git clone https://github.com/hustleradi11/Vendor-Sales-Performance.git
cd Vendor-Sales-Performance
pip install -r requirements.txt
jupyter notebook "Vendor Performance Analysis.ipynb"
```

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · SQL (SQLite) · Jupyter
