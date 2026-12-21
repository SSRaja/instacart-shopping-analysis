# Instacart shopping habits

An exploratory data analysis of grocery orders from Instacart, a grocery delivery app. It looks at when people shop, how often they come back, how much they buy and which products they order and reorder most.

## The question

What do Instacart customers' shopping habits look like: the time of day and day of the week they order, how long they wait between orders, how many items an order holds, and which products are the most popular and the most reordered?

## Data

The data comes from the TripleTen Data Scientist course and isn't included in this repository. It is based on a dataset Instacart released publicly in 2017. The notebook reads five tables from `/datasets/`, the path used on the course platform: orders, products, order contents, aisles and departments.

## Approach

- Checked every table with `info()` and `head()`, then handled missing values: missing product names were all in one aisle and department (both "missing") and were filled with `Unknown`; the missing `days_since_prior_order` values are all first orders and were left missing; the 836 missing `add_to_cart_order` values all belong to orders with more than 64 items and were set to 999.
- Removed duplicate orders (478,952 orders remain) and checked every table for duplicates.
- Checked that the hour (0 to 23) and day of the week (0 to 6) values make sense.
- Answered each question with counts, grouped tables and bar charts.

## Key results

- **Time of day:** most orders are placed between 9:00 and 17:00, with peaks at 10:00 and 15:00.
- **Days between orders:** the most common wait is 7 days, most people wait 2 to 10 days, and there is a spike at 30 days, the largest value in the data.
- **Orders per customer:** most customers placed between 1 and 10 orders.
- **Items per order:** a typical order has 5 or 6 items, and most have between 1 and 20.
- **Products:** the top 20 products are almost all produce, plus organic whole milk. Banana is first, in 66,050 orders, followed by Bag of Organic Bananas (53,297). Produce and dairy also lead the most reordered products and the items put in the cart first.

## Charts

The `charts/` folder holds the notebook's nine charts: orders by hour, orders by day of the week, days between orders, Wednesday against Saturday order hours, orders per customer, the top 20 products, items per order (all and up to 35) and the top 20 reordered products.

## Tools

Python, pandas, Matplotlib, Jupyter Notebook

## Files

```
README.md
instacart-shopping-analysis.ipynb   the analysis notebook, with its outputs
charts/                             the charts from the notebook as PNG files
```
