# Capstone 2: Emporium Sales Territory Analysis

**Author:** Mohammed Sohaib Lalmi
**Program:** Year Up United, Data Analyst Training Academy
**Cohort / Class:** [ADD YOUR COHORT OR CLASS]
**Instructor:** [ADD INSTRUCTOR NAME]
**Date:** [ADD DATE]
**Contact:** [ADD YOUR EMAIL] | [ADD YOUR LINKEDIN] | [ADD YOUR GITHUB PROFILE]

## Video

**Project video (10 min):** [ADD YOUR VIDEO LINK HERE]

## Project Goal

Emporium's marketing team needs to decide where to focus its time and money next quarter. In this project I act as the data analyst for the New York and New Jersey territories. I use the sales data to compare the two territories, find the strongest and weakest stores, learn about rewards customers and product categories, and give a recommendation.

**The question:** Where should Emporium's marketing team focus next quarter: New York or New Jersey, and on which stores and products?

## Questions Answered

1. How do the two territories compare (stores, managers, regions)?
2. What is the monthly revenue for each territory?
3. How do the stores rank within each territory?
4. Who are the top rewards customers?
5. What are the transactions and revenue per month by product category, and what do they say about popular products and growth?
6. Where should marketing focus next quarter?

## Data

Sales from January 2022 to December 2025.

| File | What it holds |
|---|---|
| `StoreSales.csv` | One row per transaction: date, store, RewardsID, product, sale amount |
| `StoreDetail.csv` | Store location, state, territory manager, region |
| `Products.csv` | Product and its category |
| `ProductCategories.csv` | Category and subcategory names |
| `customer_list.csv` | Rewards customers (pipe-separated) |

### Data issues handled

- The customer file uses a pipe (`|`) as the separator, not a comma, so it is read with `sep='|'`.
- Transaction dates are stored as text, so they are converted to real dates and grouped by month.
- Most transactions have no RewardsID. Blanks are dropped only for the rewards analysis, so revenue totals keep every sale.
- Every sale matched a product category (0 missing in both territories).

## Approach

- **KPI:** revenue per store. New Jersey has 16 stores and New York has 12, so total revenue alone would not be a fair comparison.
- **Benchmarks:** the other territory and the four flagship (best) stores.
- **Tools:** Python with **pandas** to load, clean, merge and summarize the data, and **Matplotlib** to build the charts.
- **Why this approach:** [ADD IN YOUR OWN WORDS WHY YOU CHOSE THIS KPI AND THESE CHARTS.]

## Charts

| Chart | Question | Type | Shows |
|---|---|---|---|
| Chart 1 | Q2 | Line | Monthly revenue, NY vs NJ |
| Chart 2 | Q3 | Horizontal bar | Store revenue ranking |
| Chart 3 | Q5 | Grouped bar | Average transactions per month by category |
| Chart 4 | Q5 | Multi-line | Monthly revenue by category |


## Key Findings

- **Total revenue:** New Jersey is higher ($5.18M vs $4.33M for New York).
- **Revenue per store:** New York is higher ($361K vs $323K).
- **Flagship stores:** Four stores (New York and Rochester in NY, Newark and Trenton in NJ) bring in about 26% of all revenue.
- **Paterson (NJ):** Only $67K, with sales that almost stop after 2022. This may be a closed store or missing data, and should be checked.
- **Rewards:** Only 10.4% of transactions have a RewardsID in both territories. Top customers are Julian Bashir ($6,039, NY) and Ben Linus ($4,811, NJ). The top 10 customers are 8.5% (NY) and 6.9% (NJ) of rewards revenue.
- **Categories:** Technology & Accessories is about 70% of revenue in both territories, with an average sale of $460 to $476. Stationery and Supplies has the most transactions (6,549 in NY, 8,265 in NJ) but only about $10 per sale. Books (General) has the fewest transactions.
- **Trend:** Both territories grew, and October 2025 is the highest month for both.
- **My most interesting finding:** [ADD YOUR OWN FINDING OR WHAT SURPRISED YOU.]

## Recommendation

1. Put Technology deals in the four best stores.
2. Find out why Paterson sells so little.
3. Do in other stores what the four best stores do.
4. Sell stationery together with bigger items.
5. Get more customers into the rewards program.
6. Sell more books.

**Main priority and why:**
