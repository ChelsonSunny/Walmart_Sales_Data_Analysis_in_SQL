# Walmart Sales Data Analysis

## About

This project aims to explore the Walmart Sales data to understand top performing branches and products, sales trends of different products, and customer behaviour. The aim is to study how sales strategies can be improved and optimized. The dataset is the [Kaggle Supermarket Sales dataset](https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales), used here as Walmart-style retail transaction data.

## Purposes Of The Project

The major aim of this project is to gain insight into the sales data of Walmart to understand the different factors that affect sales of the different branches.

## About Data

The dataset was obtained from the [Kaggle Supermarket Sales dataset](https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales). It contains sales transactions from three different branches, respectively located in Mandalay, Yangon and Naypyitaw. The data contains 17 columns and 1000 rows:

| Column                  | Description                             | Data Type      |
| :---------------------- | :-------------------------------------- | :------------- |
| invoice_id              | Invoice of the sales made               | VARCHAR(30)    |
| branch                  | Branch at which sales were made         | VARCHAR(5)     |
| city                    | The location of the branch              | VARCHAR(30)    |
| customer_type           | The type of the customer                | VARCHAR(30)    |
| gender                  | Gender of the customer making purchase  | VARCHAR(10)    |
| product_line            | Product line of the product sold        | VARCHAR(100)   |
| unit_price              | The price of each product               | DECIMAL(10, 2) |
| quantity                | The amount of the product sold          | INT            |
| VAT                     | The amount of tax on the purchase       | FLOAT(6, 4)    |
| total                   | The total cost of the purchase          | DECIMAL(10, 2) |
| date                    | The date on which the purchase was made | DATE           |
| time                    | The time at which the purchase was made | TIMESTAMP      |
| payment_method          | The payment method used                 | VARCHAR(15)    |
| cogs                    | Cost Of Goods sold                      | DECIMAL(10, 2) |
| gross_margin_percentage | Gross margin percentage                 | FLOAT(11, 9)   |
| gross_income            | Gross Income                            | DECIMAL(10, 2) |
| rating                  | Rating                                  | FLOAT(2, 1)    |

### Analysis List

1. Product Analysis

> Conduct analysis on the data to understand the different product lines, the products lines performing best and the product lines that need to be improved.

2. Sales Analysis

> This analysis aims to answer the question of the sales trends of product. The result of this can help us measure the effectiveness of each sales strategy the business applies and what modifications are needed to gain more sales.

3. Customer Analysis

> This analysis aims to uncover the different customers segments, purchase trends and the profitability of each customer segment.

## Approach Used

1. **Data Wrangling:** This is the first step where inspection of data is done to make sure **NULL** values and missing values are detected and data replacement methods are used to replace, missing or **NULL** values.

> 1. Build a database
> 2. Create table and insert the data.
> 3. Select columns with null values in them. There are no null values in our database as in creating the tables, we set **NOT NULL** for each field, hence null values are filtered out.

2. **Feature Engineering:** This will help us generate some new columns from existing ones.

> 1. Add a new column named `time_of_day` to give insight of sales in the Morning, Afternoon and Evening. This will help answer the question on which part of the day most sales are made.

> 2. Add a new column named `day_name` that contains the extracted days of the week on which the given transaction took place (Mon, Tue, Wed, Thur, Fri). This will help answer the question on which day of the week each branch is busiest.

> 3. Add a new column named `month_name` that contains the extracted months of the year on which the given transaction took place (Jan, Feb, Mar). Help determine which month of the year has the most sales and profit.

3. **Exploratory Data Analysis (EDA):** Exploratory data analysis is done to answer the listed questions and aims of this project.

4. **Conclusion:** see [Key Insights](#key-insights) below.

## Business Questions To Answer

### Generic Question

1. How many unique cities does the data have?
2. In which city is each branch?

### Product

1. How many unique product lines does the data have?
2. What is the most common payment method?
3. What is the most selling product line?
4. What is the total revenue by month?
5. What month had the largest COGS?
6. What product line had the largest revenue?
7. What is the city with the largest revenue?
8. What product line had the largest VAT?
9. Fetch each product line and add a column to those product line showing "Good", "Bad". Good if its greater than average sales
10. Which branch sold more products than average product sold?
11. What is the most common product line by gender?
12. What is the average rating of each product line?

### Sales

1. Number of sales made in each time of the day per weekday
2. Which of the customer types brings the most revenue?
3. Which city has the largest tax percent/ VAT (**Value Added Tax**)?
4. Which customer type pays the most in VAT?

### Customer

1. How many unique customer types does the data have?
2. How many unique payment methods does the data have?
3. What is the most common customer type?
4. Which customer type buys the most?
5. What is the gender of most of the customers?
6. What is the gender distribution per branch?
7. Which time of the day do customers give most ratings?
8. Which time of the day do customers give most ratings per branch?
9. Which day of the week has the best average ratings?
10. Which day of the week has the best average ratings per branch?


## Key Insights

Results from running [sql/02_exploratory_analysis.sql](sql/02_exploratory_analysis.sql) on the 1,000 transactions (January to March 2019, total revenue about \$322,967):

- **Branch C (Naypyitaw) is the top branch** with \$110,569 in revenue, about 4% ahead of Branches A and B (each about \$106,200).
- **Food and beverages earns the most revenue** (\$56,145), while **Electronic accessories sells the most units** (971). Health and beauty is last on both (854 units, \$49,194), which makes it the product line to improve.
- **January was the strongest month** (\$116,292), and **February the weakest** (\$97,219), a drop of about 16%.
- **Evening is the busiest time of day**: 432 of 1,000 sales and \$138,371 in revenue. Mornings bring in less than half of that (\$61,799), so staffing and promotions can follow this pattern.
- **Saturday is the busiest day** (164 sales) and **Monday the quietest** (125), but Monday has the best average rating (7.15 out of 10).
- **Members spend slightly more than normal customers** (\$327.79 vs \$318.12 per purchase on average), so growing the membership programme is a small but real lever.
- **Payment methods are evenly split**: Ewallet 345, Cash 344, Credit card 311.
- **Health and beauty is bought mostly by men** (88 vs 64 purchases), while women lead in Fashion accessories (96 vs 82).

## Revenue And Profit Calculations

```text
COGS          = unit_price * quantity
VAT           = 5% * COGS
total         = COGS + VAT            (what the customer is billed)
gross_income  = total - COGS          (equal to VAT)
gross_margin  = gross_income / total
```

VAT is added to COGS, and that total is what is billed to the customer. **Gross margin** is gross income expressed as a percentage of total revenue.

**Example with the first row in the data:**

```text
unit_price    = 74.69
quantity      = 7
COGS          = 74.69 * 7            = 522.83
VAT           = 5% * 522.83          = 26.1415
total         = 522.83 + 26.1415     = 548.9715
gross_margin  = 26.1415 / 548.9715   ≈ 4.7619%
```

## Code

Run the scripts in order: [sql/01_table_creation.sql](sql/01_table_creation.sql) creates the table, then [sql/02_exploratory_analysis.sql](sql/02_exploratory_analysis.sql) runs the analysis. The dataset is in [data/WalmartSalesData.csv](data/WalmartSalesData.csv).

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS walmartSales;

-- Create table
CREATE TABLE IF NOT EXISTS sales(
	invoice_id VARCHAR(30) NOT NULL PRIMARY KEY,
    branch VARCHAR(5) NOT NULL,
    city VARCHAR(30) NOT NULL,
    customer_type VARCHAR(30) NOT NULL,
    gender VARCHAR(30) NOT NULL,
    product_line VARCHAR(100) NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    tax_pct FLOAT(6,4) NOT NULL,
    total DECIMAL(12, 4) NOT NULL,
    date DATETIME NOT NULL,
    time TIME NOT NULL,
    payment VARCHAR(15) NOT NULL,
    cogs DECIMAL(10,2) NOT NULL,
    gross_margin_pct FLOAT(11,9),
    gross_income DECIMAL(12, 4),
    rating FLOAT(2, 1)
);
```
