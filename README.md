#  Walmart Data Analysis: End-to-End SQL + Python Project 

## 📌 Project Overview

<p align="center">
  <img src="walmart_project_pipeline_updated.png.png"
       alt="Walmart End-to-End SQL + Python Project Pipeline" 
       width="900"/>
</p>

This project demonstrates a complete end-to-end data analytics workflow using:

- **Python** for data cleaning, transformation, and loading  
- **MySQL** for advanced SQL querying and business insights  

The objective is to solve real-world retail business problems using structured SQL queries and analytical thinking.

---

# ⚙️ Tech Stack

- Python 3.8+
- MySQL
- VS Code
- Pandas
- NumPy
- SQLAlchemy
- PyMySQL
- Kaggle API

---

# 📂 Project Structure

```
|-- data/                     # Raw and cleaned datasets
|-- sql_queries/              # SQL scripts
|-- notebooks/                # Jupyter notebooks
|-- main.py                   # Data cleaning and loading script
|-- requirements.txt          # Python dependencies
|-- README.md                 # Project documentation
```

---

# 🐍 Step 1: Data Exploration & Loading (Python)

## 📥 Import Required Libraries

```python
import pandas as pd
import pymysql
from sqlalchemy import create_engine
```

---

## 📊 Load Dataset

```python
df = pd.read_csv('Walmart.csv', encoding_errors='ignore')

df.shape
df.head()
df.describe()
df.info()
```

---

## 🧹 Data Cleaning

### Identify Duplicates & Missing Values

```python
df.duplicated().sum()
df.isnull().sum()
```

### Remove Duplicates & Null Values

```python
df.drop_duplicates(inplace=True)
df.dropna(inplace=True)

df.shape
```

---

## 💰 Data Transformation

### Remove `$` Symbol & Convert to Float

```python
df['unit_price'] = df['unit_price'].str.replace('$', '').astype(float)
df.head()
```

---

## ➕ Feature Engineering

Create new column:

```
Total = unit_price × quantity
```

```python
df['Total'] = df['unit_price'] * df['quantity']
df.columns
```

---

## 💾 Save Cleaned Dataset

```python
df.to_csv('Walmart_clean_data.csv', index=False)
```

---

# 🛢 Load Data into MySQL

## 🔌 Create MySQL Connection

```python
engine_mysql = create_engine(
    "mysql+pymysql://user: password@localhost:3306/walmart_db"
)

try:
    engine_mysql
    print("MySQL connected successfully")
except:
    print("Unable to connect")
```

---

## 🏗 Create Table & Insert Data

```python
df.to_sql(
    name="walmart_table",
    con=engine_mysql,
    if_exists='append',
    index=False
)
```

✔ Automatically creates table  
✔ Inserts cleaned dataset  
✔ Appends if table already exists  

---

# 📊 Step 2: SQL Business Analysis (MySQL)

Below are the business problems solved using SQL queries.

---

## 🔹 Q1. Payment Method Analysis

```sql
SELECT 
    payment_method,
    COUNT(*) AS transaction_count,
    SUM(quantity) AS total_quantity_sold
FROM walmart_table
GROUP BY payment_method;
```

---

## 🔹 Q2. Highest Rated Category per Branch

```sql
SELECT branch, category, avg_rating
FROM (
    SELECT 
        branch,
        category,
        AVG(rating) AS avg_rating,
        RANK() OVER (PARTITION BY branch ORDER BY AVG(rating) DESC) AS rnk
    FROM walmart_table
    GROUP BY branch, category
) ranked
WHERE rnk = 1;
```

---

## 🔹 Q3. Busiest Day per Branch

```sql
SELECT branch, day_name, total_transactions
FROM (
    SELECT 
        branch,
        DAYNAME(STR_TO_DATE(date, '%d/%m/%Y')) AS day_name,
        COUNT(*) AS total_transactions,
        RANK() OVER (PARTITION BY branch ORDER BY COUNT(*) DESC) AS rnk
    FROM walmart_table
    GROUP BY branch, day_name
) ranked
WHERE rnk = 1;
```

---

## 🔹 Q4. Total Quantity Sold per Payment Method

```sql
SELECT 
    payment_method,
    SUM(quantity) AS total_quantity,
    COUNT(*) AS total_transactions
FROM walmart_table
GROUP BY payment_method;
```

---

## 🔹 Q5. Rating Analysis by City & Category

```sql
SELECT 
    city,
    category,
    AVG(rating) AS avg_rating,
    MIN(rating) AS min_rating,
    MAX(rating) AS max_rating
FROM walmart_table
GROUP BY city, category;
```

---

## 🔹 Q6. Profit Analysis by Category

**Formula:**

```
Profit = Total × profit_margin
```

```sql
SELECT 
    category,
    SUM(Total) AS total_revenue,
    SUM(Total * profit_margin) AS total_profit
FROM walmart_table
GROUP BY category
ORDER BY total_profit DESC;
```

---

## 🔹 Q7. Most Preferred Payment Method per Branch

```sql
SELECT branch, payment_method, total_transactions
FROM (
    SELECT 
        branch,
        payment_method,
        COUNT(*) AS total_transactions,
        RANK() OVER (PARTITION BY branch ORDER BY COUNT(*) DESC) AS rnk
    FROM walmart_table
    GROUP BY branch, payment_method
) ranked
WHERE rnk = 1;
```

---

## 🔹 Q8. Sales Shift Analysis

```sql
SELECT branch, shift_time, total_transactions
FROM (
    SELECT 
        branch,
        CASE 
            WHEN HOUR(STR_TO_DATE(time, '%H:%i:%s')) < 12 THEN 'Morning'
            WHEN HOUR(STR_TO_DATE(time, '%H:%i:%s')) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift_time,
        COUNT(*) AS total_transactions,
        RANK() OVER (PARTITION BY branch ORDER BY COUNT(*) DESC) AS rnk
    FROM walmart_table
    GROUP BY branch, shift_time
) ranked
WHERE rnk = 1;
```

---

## 🔹 Q9. Revenue Decrease Ratio (2023 vs 2022)

```sql
WITH revenue_2022 AS (
    SELECT 
        branch,
        SUM(Total) AS revenue
    FROM walmart_table
    WHERE YEAR(STR_TO_DATE(date, '%d/%m/%Y')) = 2022
    GROUP BY branch
),
revenue_2023 AS (
    SELECT 
        branch,
        SUM(Total) AS revenue
    FROM walmart_table
    WHERE YEAR(STR_TO_DATE(date, '%d/%m/%Y')) = 2023
    GROUP BY branch
)

SELECT 
    r22.branch,
    r22.revenue AS revenue_2022,
    r23.revenue AS revenue_2023,
    ROUND(
        ((r22.revenue - r23.revenue) / r22.revenue) * 100,
        2
    ) AS revenue_decrease_ratio
FROM revenue_2022 r22
JOIN revenue_2023 r23
    ON r22.branch = r23.branch
WHERE r22.revenue > r23.revenue
ORDER BY revenue_decrease_ratio DESC
LIMIT 5;
```

---

# 📈 Key Insights

- Most preferred payment methods per branch  
- Highest revenue-generating categories  
- Most profitable product segments  
- Peak shopping shifts  
- Year-over-year revenue comparison  

---

# 🚀 Future Improvements

- Build Power BI / Tableau dashboard  
- Add sales forecasting model  
- Automate pipeline  
- Deploy as interactive analytics application  

---

## 📜 License

This project is licensed under the MIT License.
