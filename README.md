# Instacart: what goes into the cart first

An exploratory analysis of grocery orders from Instacart: when people order, how often they come back, what they buy, and which products they reach for first.

It is the Sprint 2 project (Exploratory Data Analysis) of TripleTen's Data Scientist program. The data is a reduced and modified copy, prepared by the course, of the dataset Instacart released publicly in 2017.

**Notebook:** [instacart-shopping-analysis.ipynb](instacart-shopping-analysis.ipynb)

## Which products go in first

Bananas are the product most often added to the cart first, but they are also in the most orders, so the count mostly measures popularity. The rate says more: of the orders that contain a product, in how many is it the first item? And since any item in a 5-item order has a 1 in 5 chance of being first, each product's rate is compared with what chance would give for the orders it appears in.

![How often the 20 most ordered products are added to the cart first, compared with chance](charts/10-first-add-rate-vs-chance-top20-products.png)

- Banana (first in 23.6% of its orders) and Organic Whole Milk (22.3%) go in first about twice as often as chance. Organic Baby Spinach, the fourth most ordered product, goes in first about as often as chance. Limes, garlic and zucchini go in first less often than chance.
- Among the 739 products with at least 1,000 orders, 14 of the 15 that are added first most often compared with chance are kinds of milk.
- Soda has one of the highest raw rates (34.4%), but it is bought in small orders, where any item is likely to be first. Against chance it is only 1.2 times.
- The products added first are the ones people reorder: for those 739 products the correlation between the two is 0.60.

The data can't say why. Habit (people start with the staples they know they need), the interface (if the app shows past purchases first, those are the easiest to add first) and the reason for the order (the milk ran out) all fit, and the dataset has no record of what each customer was shown. The notebook ends with a test that could separate them: show a random group of customers the same products in a different order and compare the first item, the time to add it and the finished order. That test is a proposal. It has not been run.

## Other results

- Most orders are placed between 9:00 and 17:00, with peaks at 10:00 and 15:00.
- The most common wait between orders is 7 days, and most customers wait 2 to 10 days. A spike at 30 days is the largest value the data holds.
- A typical order has 5 or 6 items.
- The 20 most ordered products are almost all produce, plus organic whole milk. Banana is in 66,050 orders.

![Number of orders by hour of the day](charts/01-orders-by-hour.png)

## Approach

- Looked at each of the five tables, then handled missing values: missing product names all sit in one aisle and department (both called "missing") and were filled with `Unknown`; missing `days_since_prior_order` values are all first orders and were left missing; the 836 missing cart positions all belong to orders with more than 64 items and were set to 999, as the course brief asked.
- Removed duplicate orders (478,952 remain) and checked every table for duplicates.
- Answered each question with counts, grouped tables and bar charts.

## What was added after the course project

The last section of the notebook: first-add rates compared with chance, the reorder ranking limited to products with at least 1,000 orders, and the proposed test. The course's section labels were replaced with plain headings. Everything else is the project as submitted. The charts use one common style, set in a cell after the imports. The numbers they show are unchanged. The bar colors now come from that style.

## Limits

- Everything here is an observed pattern, and none of it shows cause.
- The reorder proportion per product is unstable for rare products: 1,809 products have a proportion of exactly 1, and half of those were ordered once.
- The day-of-week numbers have no labels in the data. The notebook assumes 0 is Sunday.

## Data

Five semicolon-separated files from the TripleTen course, not included in this repository:

- `instacart_orders.csv`: `order_id`, `user_id`, `order_number`, `order_dow`, `order_hour_of_day`, `days_since_prior_order`
- `order_products.csv`: `order_id`, `product_id`, `add_to_cart_order`, `reordered`
- `products.csv`: `product_id`, `product_name`, `aisle_id`, `department_id`
- `aisles.csv` and `departments.csv`: ids and names

## Run it

The notebook looks for the data in `/datasets` (the course platform), then in a `data/` folder next to the notebook. Setting the `DATA_DIR` environment variable overrides both.

```
python3.9 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook instacart-shopping-analysis.ipynb
```

`requirements.txt` pins the versions the notebook was last run with, on Python 3.9.

## Tools

Python, pandas, Matplotlib, Jupyter
