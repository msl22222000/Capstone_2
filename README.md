# Capstone 2: Emporium Sales Territory Analysis

| | |
|---|---|
| **Author** | Mohammed Sohaib Lalmi |
| **Program** | Year Up United, Data Analyst Training Academy |
| **Territories** | New York (East region) and New Jersey (Northeast region) |
| **Project video** | https://yearuptemp-my.sharepoint.com/:v:/g/personal/mlalmi_my_yearupunited_org/IQCT4_K3bGooTYY8aBbgoxnpAYeNrE22AFkRzZmg7RtI9Rc?e=xja26t&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D |

---

## Project Goal

Emporium's marketing team needs to decide where to focus its time and money next quarter. I act as the data analyst for the New York and New Jersey territories. I use the sales data to compare the two territories, find the strongest and weakest stores, learn about rewards customers and product categories, and give a recommendation.

**The question:** Where should Emporium's marketing team focus next quarter: New York or New Jersey, and on which stores and products?

## Questions Answered

1. How do the two territories compare (stores, managers, regions)?
2. What is the monthly revenue for each territory?
3. How do the stores rank within each territory?
4. Who are the top rewards customers?
5. What are the transactions and revenue per month by product category?
6. Where should marketing focus next quarter?

---

## Tools Used

| Tool | What I used it for |
|---|---|
| Python | The programming language for the whole analysis |
| Jupyter Notebook | Writing and running the code, tables and charts |
| pandas | Loading, cleaning, merging and summarizing the data |
| Matplotlib | Building the charts |
| NumPy | Supporting numeric calculations |
| Git Bash | Running Git commands from my computer |
| Git | Tracking changes with daily commits |
| GitHub | Storing the project and sharing it |

---

## Data

Sales from January 2022 to December 2025.

| File | What it holds |
|---|---|
| `StoreSales.csv` | One row per transaction: date, store, RewardsID, product, sale amount |
| `StoreDetail.csv` | Store location, state, territory manager, region |
| `Products.csv` | Product and its category |
| `ProductCategories.csv` | Category and subcategory names |
| `customer_list.csv` | Rewards customers (pipe-separated) |

**Data issues handled**

- The customer file uses a pipe (`|`) as the separator, so it is read with `sep='|'`.
- Transaction dates are stored as text, so they are converted to real dates and grouped by month.
- Most transactions have no RewardsID. Blanks are dropped only for the rewards analysis, so revenue totals keep every sale.
- Every sale matched a product category (0 missing).

---

## Approach

- **KPI:** revenue per store. New Jersey has 16 stores and New York has 12, so total revenue alone is not a fair comparison.
- **Benchmarks:** the other territory and the four flagship (best) stores.

## Charts

| Chart | Question | Type | Shows |
|---|---|---|---|
| Chart 1 | Q2 | Line | Monthly revenue, NY vs NJ |
| Chart 2 | Q3 | Horizontal bar | Store revenue ranking |
| Chart 3 | Q5 | Grouped bar | Average transactions per month by category |
| Chart 4 | Q5 | Multi-line | Monthly revenue by category |

---

## Key Findings

| Topic | Finding |
|---|---|
| Total revenue | New Jersey is higher: $5.18M vs $4.33M |
| Revenue per store | New York is higher: $361K vs $323K |
| Best stores | New York, Rochester, Newark and Trenton bring in about 26% of all revenue |
| Paterson (NJ) | Only $67K, and sales almost stop after 2022. This may be a closed store or missing data |
| Rewards | Only 10.4% of transactions have a RewardsID. Top customers: Julian Bashir ($6,039, NY) and Ben Linus ($4,811, NJ) |
| Categories | Technology & Accessories is about 70% of revenue. Stationery has the most transactions but only about $10 per sale. Books has the fewest transactions |
| Trend | Both territories grew. October 2025 is the highest month for both |

## Recommendation

1. Put Technology deals in the four best stores.
2. Find out why Paterson sells so little.
3. Do in other stores what the four best stores do.
4. Sell stationery together with bigger items.
5. Get more customers into the rewards program.
6. Sell more books.

## Limitations

The data shows what happened, not why. It does not explain the October 2025 spike or the drop at Paterson, so the managers should be asked before acting on those.

---

## Files

- `lalmi_sales_analysis.ipynb`: the full analysis notebook
- `README.md`: this file

## How to Run

1. Put the CSV files in the same folder as the notebook.
2. Install `pandas`, `matplotlib` and `numpy`.
3. Open `lalmi_sales_analysis.ipynb` in Jupyter and choose **Restart & Run All**.
