# Casestudy-data-cleaning
**Eniac Discount Strategy Review**

A data analysis project examining whether Eniac (an online Apple products & accessories retailer) should keep offering discounts — and if so, how big they should be and on which products.

**Project Summary**
Discounting is a common growth lever, but it isn't free — every percentage point off is revenue given up on that order. This project analyzes 15 months of Eniac's order history (January 2017 – March 2018) to answer a simple question:

Should Eniac keep offering discounts, and if so — how big should they be, and on what products?

The analysis covers 40,985 completed orders, $7.8M in total revenue, and $1.52M in total discounts given (16 cents of every $1 of gross value).

**Key Findings**
Small discounts pay for themselves; big ones don't — orders with 35%+ off are 17.4% of orders but only 4.9% of revenue.
Bigger discounts don't fill bigger carts — basket size stays flat at 13–15 items regardless of discount depth (5% to 45%).
Categories that discount less, earn more — Mobile Devices leads revenue ($1.85M) with the smallest average discount (9.0%).


**Recommendations**
Cap everyday discounts at 5–15% off
Reserve discounts over 25% for clearing old stock only
Don't discount Mobile Devices (best-selling category) to compete on price
Keep seasonal discounts within 15–22%


**Methodology & Tools**
Data cleaning: Python (pandas) — cleaning and preparing raw order-line data, handling discount calculations, grouping orders by discount tier and category.
Visualization: Seaborn / Matplotlib — charting discount-tier revenue share, basket size by discount level, and category-level revenue vs. discount comparisons.
Data source: Eniac order history, January 2017 – March 2018.


**Repository Contents**
Eniac_Discount_Strategy_.pptx — Final presentation summarizing the analysis, findings, and recommendations.
Data cleaning and visualization scripts (add paths here, e.g. notebooks/, scripts/).

**Deliverable**
The final output is a stakeholder-facing presentation (Discount Strategy Review: Where to Draw the Line) walking through the data, core finding, order trends, category breakdown, and final recommendations.
