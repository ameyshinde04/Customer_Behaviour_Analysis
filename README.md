# Customer Behaviour Analysis

An end-to-end data analysis project on customer shopping behaviour, built with **Python (Pandas), MySQL, SQL, and Power BI**. The project cleans raw transactional data, engineers analysis-ready features, loads the result into a relational database for querying, and visualises spending trends in an interactive dashboard.

## Dataset

- **Source:** Kaggle customer shopping behaviour dataset
- **Size:** 3,900 records × 18 columns
- **Fields include:** age, gender, item purchased, category, purchase amount (USD), location, size, colour, season, review rating, subscription status, shipping type, discount applied, previous purchases, payment method, and purchase frequency
- **File in this repo:** `customer_shopping_behavior.csv`

## What I did

### 1. Data cleaning (`data.ipynb`)
- Loaded the CSV with Pandas and profiled it (`info`, `describe`, missing-value counts)
- Found **37 missing review ratings** and filled them with the **median rating for each product category**, so imputation respects category-level rating patterns instead of using one global value
- Standardised column names to lowercase `snake_case` (e.g. `Purchase Amount (USD)` → `purchase_amount`)

### 2. Feature engineering
- **`age_group`** — customers segmented into Young Adult / Adult / Middle Aged / Senior using age quartiles (`pd.qcut`)
- **`purchase_frequency_days`** — text frequencies converted to a numeric interval (Weekly = 7, Fortnightly/Bi-Weekly = 14, Monthly = 30, Quarterly/Every 3 Months = 90, Annually = 365) so purchase cadence can be analysed quantitatively
- Checked that `discount_applied` and `promo_code_used` were identical for every record, then **dropped the redundant `promo_code_used` column**

### 3. SQL layer
- Loaded the cleaned dataframe into a **MySQL** database (`customer_behaviour`, table `customers`) using SQLAlchemy + PyMySQL
- Queried the loaded table with SQL to verify the load and support further analysis

### 4. Dashboard
- Built interactive **Power BI** dashboards on spending and behaviour trends (category, season, subscription, discount, and payment-method breakdowns) from the cleaned data

## Key findings

- **Average purchase amount is $59.76** and average customer age is about **44 years**
- **Clothing drives the most revenue** ($104,264 from 1,737 purchases), followed by Accessories ($74,200), Footwear ($36,093), and Outerwear ($18,524)
- Average spend per purchase is **very similar across categories** ($57–$60), so revenue differences are driven mainly by **purchase volume, not basket size**
- Average spend also differs little by gender (Female $60.25 vs Male $59.54), subscription status (Yes $59.49 vs No $59.87), or discount use (Yes $59.28 vs No $60.13) — discounts and subscriptions do not appear to raise per-order value in this dataset
- Purchases are spread fairly evenly across seasons (955–999 per season) and payment methods (PayPal, credit card, cash, debit card, Venmo, bank transfer)

## Tech stack

Python · Pandas · Jupyter Notebook · MySQL · SQLAlchemy · PyMySQL · SQL · Power BI

## How to run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install pandas sqlalchemy pymysql
   ```
3. Open `data.ipynb` and run the cells in order
4. For the MySQL step, create a local database named `customer_behaviour` and set your own connection string — **never commit real credentials**; use an environment variable instead:
   ```python
   import os
   from sqlalchemy import create_engine
   engine = create_engine(os.environ["DATABASE_URL"])
   ```

## Repository contents

| File | Description |
|---|---|
| `customer_shopping_behavior.csv` | Raw dataset (3,900 records) |
| `data.ipynb` | Cleaning, feature engineering, and MySQL load notebook |

## Author

**Amey Shinde** — AI / Data Analyst fresher, Pune
GitHub: [@ameyshinde04](https://github.com/ameyshinde04)
