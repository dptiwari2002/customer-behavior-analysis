# Customer Shopping Behavior Analysis

An end-to-end data analytics project that looks at **3,900 retail purchases** to understand who buys, what they buy, and what drives spending. The data was cleaned in **Python (pandas)**, loaded into **MySQL** to answer 10 business questions, and presented in an interactive **Power BI** dashboard.

---

## Project goal

- Which customer groups bring in the most revenue?
- Do discounts, subscriptions and shipping options change how much people spend?
- Which products are most popular and best rated in each category?
- How loyal is the customer base?

---

## Dataset

| | |
|---|---|
| **File** | `customer_shopping_behavior.csv` |
| **Rows** | 3,900 (one row per customer purchase) |
| **Columns** | 18 |
| **Total revenue** | $233,081 |
| **Missing values** | 37 in `Review Rating` (filled with the median rating of the same category) |

---

## Tools used

- **Python** (pandas, SQLAlchemy, PyMySQL, Jupyter Notebook): data cleaning and loading into MySQL
- **MySQL**: aggregations, subqueries, CTEs, window functions
- **Power BI**: interactive dashboard

---

## Files

```
customer-behavior-analysis/
├── customer_shopping_behavior.csv
├── customer_behavior_analysis.ipynb
├── customer_behavior_analysis.sql
├── customer_behavior_dashboard.pbix
├── Customer Shopping Behavior Analysis.docx
└── README.md
```

---

## Data cleaning (Python)

1. Loaded the CSV with pandas and checked data types, summary statistics and missing values.
2. Filled the 37 missing `Review Rating` values with the median rating of the same category.
3. Renamed columns to `snake_case` so they are easy to query in SQL.
4. Created `age_group` with `pd.qcut(age, q=4)`: Young Adult (18 to 31), Adult (32 to 44), Middle-age (45 to 57), Senior (58 to 70).
5. Created `purchase_frequency_day`: Weekly = 7, Fortnightly / Bi-Weekly = 14, Monthly = 30, Quarterly / Every 3 Months = 90, Annually = 365.
6. Dropped `promo_code_used` because it is identical to `discount_applied` in every row.
7. Loaded the clean data into MySQL as the `customer` table.

---

## Business questions and key insights (SQL)

**Q1. Revenue by gender:** Male **$157,890 (68%)**, Female **$75,191 (32%)**.

**Q2. Discount users who spent above average ($59.76):** **839 customers**, half of all discount users.

**Q3. Top 5 products by rating:** Gloves 3.86, Sandals 3.84, Boots 3.82, Hat 3.80, Handbag 3.78.

**Q4. Shipping:** Express **$60.48** vs Standard **$58.46** average order.

**Q5. Subscribers:**

| Subscription | Customers | Avg spend | Total revenue |
|---|---|---|---|
| No | 2,847 | $59.87 | $170,436 |
| Yes | 1,053 | $59.49 | $62,645 |

Subscribers do not spend more per order, and only 27% of customers subscribe.

**Q6. Most discounted products:** Hat 50.0%, Sneakers 49.7%, Coat 49.1%, Sweater 48.2%, Pants 47.4%.

**Q7. Customer segments:** Loyal 3,116 (80%), Returning 701 (18%), New 83 (2%).

**Q8. Top 3 products per category:**

| Category | #1 | #2 | #3 |
|---|---|---|---|
| Accessories | Jewelry (171) | Belt (161) | Sunglasses (161) |
| Clothing | Blouse (171) | Pants (171) | Shirt (169) |
| Footwear | Sandals (160) | Shoes (150) | Sneakers (145) |
| Outerwear | Jacket (163) | Coat (161) | |

**Q9. Repeat buyers (more than 5 purchases):** 958 of 3,476 (28%) subscribe, almost the same as the overall 27%.

**Q10. Revenue by age group:** Young Adult $62,143, Middle-age $59,197, Adult $55,978, Senior $55,763.

---

## Dashboard (Power BI)

DASHBOARD_IMAGE

> "Customer Shopping Behavior Analysis.docx"

---

## Recommendations

1. **Grow subscriptions** with clear subscriber-only benefits.
2. **Reward loyal customers**, who make up 80% of the base.
3. **Review discounts** on Hats, Sneakers and Coats.
4. **Promote best sellers** like Jewelry, Blouse, Pants, Sandals and Jacket.
5. **Target young adults and Express shoppers**, who bring the most revenue.

---

## How to run

1. `pip install pandas sqlalchemy pymysql`
2. In MySQL: `CREATE DATABASE customer_behavior;`
3. Open `customer_behavior_analysis.ipynb`, add your own MySQL username and password, and run all cells.
4. Run `customer_behavior_analysis.sql` in MySQL Workbench.
5. Open `customer_behavior_dashboard.pbix` in Power BI Desktop.

---

## Author

**[Devi Prakash Tiwari]** · [LinkedIn](https://www.linkedin.com/in/dp-tiwari2002/)
