# Sales Data Analysis & Revenue Reporting System with Dashboard

A Python-based system that reads sales transactions from a CSV file, calculates revenue, finds top performers, analyses monthly trends, exports a final report and draws a four-chart dashboard.

> **Internship project**: Data Analytics with AI & ML, Institute for Advanced Learning and Skill Development (IALSD), Kolkata (05 Jan – 21 Jan 2026)
> **Submitted by:** Debarati Saha, BCA 4th Semester, B.P. Poddar Institute of Management & Technology (BPPIMT)
> **Project guide:** Soumen Banerjee

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Dataset](#dataset)
5. [Installation](#installation)
6. [How to Run](#how-to-run)
7. [How It Works](#how-it-works)
8. [Sample Results](#sample-results)
9. [Dashboard](#dashboard)
10. [Limitations](#limitations)
11. [Future Scope](#future-scope)
12. [Author](#author)

---

## Features

- Loads sales data from a CSV file and converts dates to proper datetime format
- Handles missing values (filled with `0`)
- Calculates revenue for every sale (`Quantity × UnitPrice`)
- Prints total revenue and average revenue per sale
- Finds the top product category and the top customer
- Builds a month-by-month revenue table
- Exports the processed data to `final_sales_report.csv`
- Draws a dashboard with four charts and saves it as `sales_dashboard.png`
- Logs the start and end of every function using a decorator

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Programming language |
| Pandas | Data loading, grouping and analysis |
| NumPy | Sum and mean calculations |
| Matplotlib | Chart drawing |
| Seaborn | Chart styling |
| VS Code | Development environment |

## Project Structure

```
.
├── report2.py               # Main program (all the code)
├── sales_history.csv        # Input: raw sales data
├── final_sales_report.csv   # Output: processed report (created on run)
├── sales_dashboard.png      # Output: dashboard image (created on run)
└── README.md
```

## Dataset

`sales_history.csv` holds 94 sales (invoices `INV1000` to `INV1093`) from February 2023 to December 2025.

| Column | Description |
|--------|-------------|
| `CustomerID` | Customer identifier (e.g. `C5361`) |
| `Product ID` | Invoice / product identifier |
| `Product-category` | Phone, Laptop, Chair, Printer, Monitor, Desk, Tablet |
| `PurchaseDate` | Date of purchase (`YYYY-MM-DD`) |
| `Quantity` | Units sold |
| `UnitPrice` | Price per unit (₹) |
| `ProductCategory` | Broad group: Electronics, Furniture, Office Supplies |
| `PaymentMethod` | Cash, Debit Card, Credit Card, Gift Card, Online |
| `ReviewRating` | Customer rating (1–5) |
| `TotalPrice` | Total price column from the raw file |

The program adds two columns in the exported report: `CalculatedRevenue` and `Month`.

## Installation

1. Install Python 3.8 or newer.
2. (Optional) Create a virtual environment:

   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```

3. Install the libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn
   ```

## How to Run

Keep `report2.py` and `sales_history.csv` in the **same folder**, then run:

```bash
python report2.py
```

The program prints the data table and results in the terminal, creates `final_sales_report.csv` and `sales_dashboard.png`, and opens the dashboard in a window.

> The CSV path is relative (`sales_history.csv`), so run the command from the folder that contains the file.

## How It Works

| Function | What it does |
|----------|--------------|
| `log_function` | Decorator that prints a start and end message for each function |
| `load_data()` | Reads the CSV, converts `PurchaseDate`, fills missing values, prints the table |
| `calculate_revenue(df)` | Adds `CalculatedRevenue`, prints total and average revenue |
| `top_product_customer(df)` | Finds the category and customer with the highest revenue (`groupby` + `idxmax`) |
| `monthly_sales_trend(df)` | Groups revenue by month and prints the monthly table |
| `export_report(df)` | Saves the processed data to `final_sales_report.csv` |
| `sales_dashboard(df)` | Draws four charts and saves `sales_dashboard.png` |
| `main()` | Runs all steps in order |

Core calculation:

```python
df["CalculatedRevenue"] = df["Quantity"] * df["UnitPrice"]
top_product = df.groupby("Product-category")["CalculatedRevenue"].sum().idxmax()
```

## Sample Results

Results from running `report2.py` on the included `sales_history.csv`:

```
================ SALES SUMMARY ================
Total Revenue   : ₹191443.15
Average Revenue : ₹2036.63

================ TOP PERFORMERS ================
Top Product Category : Desk
Top Customer         : C9070
```

| Metric | Value |
|--------|-------|
| Total sales | 94 (from 93 customers) |
| Total revenue | ₹1,91,443.15 |
| Average revenue per sale | ₹2,036.63 |
| Top category | Desk (about ₹42,096) |
| Top customer | C9070 (about ₹6,050) |
| Highest month | Nov 2025 (about ₹12,759) |
| Lowest month | Feb 2024 (about ₹180) |

October 2023 has no sales, so it does not appear in the monthly table.

## Dashboard

The dashboard (`sales_dashboard.png`) has four charts:

1. **Monthly Revenue Trend**: line chart of revenue per month
2. **Revenue by Product Category**: bar chart across the seven categories
3. **Top 5 Customers by Revenue**: bar chart of the highest-spending customers
4. **Revenue Distribution**: histogram of revenue per sale

![Sales Dashboard](sales_dashboard.png)

## Limitations

- Works only with structured CSV data
- Does not update in real time
- The dashboard is static (not interactive)
- Needs basic Python knowledge to modify
- Month labels on the line chart can look crowded

## Future Scope

- Interactive dashboard (for example with Plotly or Streamlit)
- Sales forecasting with machine learning
- Connecting a live database instead of a CSV file
- Command-line options for the input file path and date range

## Author

**Debarati Saha**
BCA 4th Semester, B.P. Poddar Institute of Management & Technology, Kolkata
University Roll No.: 30142724060
