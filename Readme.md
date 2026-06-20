# 📊 Customer Shopping Behavior Analysis

An end-to-end data analytics project focused on understanding **customer shopping behavior**, spending patterns, subscription impact, and product performance using **Python, SQL, PostgreSQL, and Power BI**.

---

## 🚀 Project Overview

Businesses generate large volumes of customer transaction data, but extracting actionable insights from that data is challenging.

This project analyzes customer shopping behavior to answer key business questions such as:

* Which customer segment generates the most revenue?
* Do subscribers spend more than non-subscribers?
* Which products are most popular in each category?
* How effective are discounts in driving purchases?
* Which age groups contribute most to sales?

The goal is to transform raw data into meaningful insights that help improve:

* Customer retention
* Revenue growth
* Marketing strategy
* Inventory planning

---

## 🛠 Tech Stack

* **Python** → Data cleaning & preprocessing
* **Pandas / NumPy** → Data manipulation
* **SQL** → Business analysis
* **PostgreSQL** → Database storage
* **SQLAlchemy** → Database connection
* **Power BI** → Dashboard & visualization
* **Jupyter Notebook** → Analysis workflow

Tools used:

* Jupyter Notebook
* PostgreSQL
* Microsoft Power BI

---

## 📂 Project Structure

```bash
.
├── Customer_churn.ipynb          # Data cleaning and preprocessing
├── Customer_CSQL_analysis.sql   # SQL business queries
├── customer.pbix                # Power BI dashboard
├── README.md                    # Project documentation
```

---

## 📁 Dataset Features

The dataset contains customer purchase behavior information including:

* Customer ID
* Age
* Gender
* Product Category
* Product Purchased
* Purchase Amount (USD)
* Review Rating
* Subscription Status
* Shipping Type
* Discount Applied
* Previous Purchases
* Purchase Frequency

---

## 🧹 Data Cleaning & Preprocessing

### 1. Missing Value Handling

Missing values in **Review Rating** were filled using category-wise median.

```python
df['Review Rating'] = df.groupby('Category')['Review Rating'].transform(
    lambda x: x.fillna(x.median())
)
```

---

### 2. Column Standardization

* Converted column names to lowercase
* Removed spaces and special characters
* Renamed lengthy columns

Example:

```python
purchase_amount_(usd) → purchase_amount
```

---

### 3. Feature Engineering

#### Age Segmentation

Customers were grouped into:

* Young Adult
* Adult
* Middle-Aged
* Senior

#### Purchase Frequency Mapping

Converted categorical purchase frequency into numeric days:

| Frequency | Days |
| --------- | ---- |
| Weekly    | 7    |
| Monthly   | 30   |
| Quarterly | 90   |
| Annually  | 365  |

---

### 4. Redundant Column Removal

Observed duplicate information in:

* `discount_applied`
* `promo_code_used`

Removed redundant column:

* `promo_code_used`

---

## 🗄 Database Integration

Cleaned data was loaded into PostgreSQL using SQLAlchemy.

Workflow:

1. Clean raw data
2. Connect to PostgreSQL
3. Create database table
4. Insert processed records
5. Perform SQL analysis

---

# 📈 SQL Analysis

The following business questions were answered using SQL.

---

## 1. Revenue by Gender

Analyzed revenue contribution by gender.

**Insight:** Helps identify major spending groups.

---

## 2. Discount Users Spending Above Average

Identified customers using discounts but spending above average.

**Business Value:** Useful for loyalty campaigns.

---

## 3. Top 5 Highest Rated Products

Calculated products with highest average review ratings.

**Business Value:** Helps in promotions and recommendations.

---

## 4. Shipping Type Comparison

Compared:

* Standard Shipping
* Express Shipping

Based on average purchase amount.

---

## 5. Subscription Impact on Revenue

Compared:

* Subscriber count
* Average spending
* Total revenue

**Goal:** Measure subscription effectiveness.

---

## 6. Products With Highest Discount Usage

Identified products most dependent on discounts.

**Insight:** Shows price-sensitive products.

---

## 7. Customer Segmentation

Customers segmented into:

| Segment   | Criteria       |
| --------- | -------------- |
| New       | 1 purchase     |
| Returning | 2–10 purchases |
| Loyal     | 10+ purchases  |

---

## 8. Top Products by Category

Used:

* CTE
* Window Functions
* ROW_NUMBER()

Found top products in each category.

---

## 9. Repeat Buyers vs Subscription

Analyzed subscription adoption among repeat buyers.

---

## 10. Revenue by Age Group

Determined which age group contributes most to revenue.

---

# 📊 Power BI Dashboard

Dashboard includes:

### KPI Cards

* Total Revenue
* Total Customers
* Average Order Value
* Subscription Rate
* Repeat Customer Percentage

### Visualizations

* Revenue by Gender
* Revenue by Age Group
* Subscription Distribution
* Top Products
* Discount Usage Analysis
* Shipping Type Analysis
* Customer Segmentation

---

## 🔍 Key Insights

### Customer Behavior

* Loyal customers contribute significantly to revenue
* Repeat buyers are more likely to subscribe

### Pricing

* Discounts improve purchase frequency
* Some products heavily depend on promotions

### Product Performance

* Highly rated products show strong customer satisfaction
* Top products dominate category sales

### Demographics

* Certain age groups generate more revenue
* Spending behavior varies across customer segments

---

## ⚠ Challenges Faced

* Handling missing values
* Feature engineering from categorical data
* Removing redundant columns
* Writing optimized SQL queries
* Building meaningful dashboard visuals

---

## 🎯 Future Improvements

Potential extensions for this project:

* Customer churn prediction using ML
* Customer lifetime value prediction
* Recommendation system
* Sales forecasting

---

## 👨‍💻 Author

**Shaan Dubey**
B.Tech CSE (AI & ML)
Interested in Data Analytics, Machine Learning, and Business Intelligence

GitHub: [GitHub Profile](https://github.com/shaan-0809)

