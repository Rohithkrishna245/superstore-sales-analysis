# Superstore Sales Analysis

## Project Goal
Analyse retail order data to find what drives sales and profit, and recommend how the business can improve its profit margin.

## Business Questions
- Which categories and sub-categories make or lose money?
- Which regions and customer segments perform best?
- How do discounts affect profit?
- When do sales peak?

## Dataset
- Superstore retail orders, 9,994 rows and 20 columns
- Key columns: Order Date, Ship Mode, Segment, Region, State, Category, Sub-Category, Sales, Quantity, Discount, Profit
- Source: Kaggle "Sample Superstore" dataset

## Tools Used
- Python
- Pandas (cleaning and analysis)
- Matplotlib and Seaborn (visualisation)
- Google Colab (notebook environment)

## Process
1. Loaded and inspected the data
2. Cleaned it: converted dates, checked nulls and duplicates, created Year, Month and Shipping Days columns
3. Calculated KPIs and grouped data by category, region, segment and time
4. Visualised the findings and wrote recommendations

## Key Insights
1. Total sales were 5.8M with a profit of 121K, a margin of only 2.1%.
2. Tables, Machines and Bookcases lose money. Furniture overall is loss-making.
3. Discounts of 20% and above give negative average profit.
4. East is the most profitable region and Central the weakest.
5. Sales peak in November and December, more than double a typical month.


## Recommendations
- Cap discounts at 10-20%.
- Reprice or drop loss-making sub-categories.
- Focus marketing on the East region and the Consumer segment.
- Prepare inventory and campaigns before November.

## Files
- `Superstore_Sales_Analysis.ipynb`: full analysis notebook
- `images/`: chart screenshots
