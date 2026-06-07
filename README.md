# 📊 Customer Behavior Analysis
### End-to-End Data Analytics Project | Python · SQL Server · Power BI

---

## 📌 Project Overview

This project presents a complete, end-to-end data analytics workflow built on a real-world customer shopping behavior dataset. The goal is to simulate how a professional Data Analyst operates — from raw data ingestion and cleaning, all the way through SQL-based business analysis and interactive Power BI dashboard reporting.

The project covers all critical stages of the analytics pipeline:

- ✅ Data Loading & Exploration
- ✅ Data Cleaning & Null Value Treatment
- ✅ Feature Engineering
- ✅ Python to SQL Server Integration
- ✅ SQL-Based Business Analysis
- ✅ Power BI Dashboard & Reporting

---

## 🛠️ Tools & Technologies

| Layer | Tools Used |
|---|---|
| Language | Python 3.x |
| Libraries | Pandas, NumPy, pyodbc, SQLAlchemy |
| Database | Microsoft SQL Server (ODBC Driver 17) |
| Visualization | Power BI (DAX, Power Query) |
| Environment | Jupyter Notebook |

---

## 📂 Project Structure

```
customer-behavior-analysis/
│
├── Customer_Behaviour.ipynb          # Data cleaning, EDA & SQL data loading
├── customer_behavior_queries.sql     # SQL business insight queries
├── customer_behavior_dashboard.pbix  # Power BI interactive dashboard
├── customer_shopping_behavior.csv    # Raw dataset
└── README.md
```

---

## 🔍 Step-by-Step Workflow

### 1️⃣ Data Loading & Exploration
- Loaded raw CSV dataset using **Pandas**
- Explored dataset structure using `df.describe()`, `df.columns`, and `df.isnull().sum()`
- Configured display settings for full visibility of all rows and columns

### 2️⃣ Data Cleaning
- Identified and handled **null values** in the `Review Rating` column using **category-wise median imputation**
  ```python
  df['Review Rating'] = df.groupby('Category')['Review Rating'].transform(lambda x: x.fillna(x.median()))
  ```
- Standardised all column names to **lowercase with underscores** for SQL compatibility
- Renamed `purchase_amount_(usd)` → `purchase_amount` for cleaner querying

### 3️⃣ Feature Engineering
- Created `age_group` column using **quartile-based binning** (Young Adult, Adult, Middle-aged, Senior)
  ```python
  df['age_group'] = pd.qcut(df['age'], q=4, labels=['Young Adult', 'Adult', 'Middle-aged', 'Senior'])
  ```
- Created `purchase_frequency_days` column by mapping frequency labels to numeric values (Weekly → 7, Monthly → 30, etc.)

### 4️⃣ Python → SQL Server Integration
- Connected Python to local **SQL Server** using `pyodbc` and `SQLAlchemy`
- Loaded the cleaned DataFrame directly into SQL Server as a table using `df.to_sql()`
  ```python
  engine = create_engine(
      "mssql+pyodbc://localhost/Customer_behavior?driver=ODBC+Driver+17+for+SQL+Server&trusted_connection=yes"
  )
  df.to_sql(name='Customers', con=engine, if_exists='fail', index=False)
  ```
- Verified data load by querying back with `pd.read_sql_query()`

### 5️⃣ SQL Business Analysis
- Ran SQL queries to extract insights on:
  - Customer segmentation by age group and category
  - Purchase patterns and frequency trends
  - Revenue KPIs — total revenue, average order value, order count
  - Discount impact on purchase behavior
  - Top performing product categories

### 6️⃣ Power BI Dashboard
- Connected Power BI directly to SQL Server database
- Transformed data using **Power Query**
- Built **DAX measures** for dynamic KPI calculations
- Designed a two-page interactive dashboard covering:
  - Sales trends and category-wise performance
  - Customer segmentation insights
  - Top sellers and discount analysis

---

## 📈 Key Insights

- Identified high-value customer segments based on age group and purchase frequency
- Analysed which product categories drive the most revenue
- Measured the effect of discounts on purchase amount and review ratings
- Tracked purchase frequency patterns to identify loyal vs. one-time buyers

---

## ⚙️ How to Run This Project

### Prerequisites
- Python 3.x with Pandas, pyodbc, SQLAlchemy installed
- Microsoft SQL Server (local instance)
- ODBC Driver 17 for SQL Server
- Power BI Desktop

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/customer-behavior-analysis.git
   cd customer-behavior-analysis
   ```

2. **Install required Python libraries**
   ```bash
   pip install pandas pyodbc sqlalchemy
   ```

3. **Set up SQL Server**
   - Create a database named `Customer_behavior` in SQL Server
   - Update the connection string in the notebook with your server credentials

4. **Run the Jupyter Notebook**
   - Open `Customer_Behaviour.ipynb`
   - Run all cells to clean data and load it into SQL Server

5. **Run SQL Queries**
   - Open `customer_behavior_queries.sql` in SQL Server Management Studio (SSMS)
   - Execute queries to extract business insights

6. **Open Power BI Dashboard**
   - Open `customer_behavior_dashboard.pbix` in Power BI Desktop
   - Refresh data connection to your local SQL Server

---

## 👨‍💻 About Me

**Gagan Tiwari** — Data Analyst | Pune, Maharashtra

Fresher transitioning into Data Analytics with 6 years of hands-on experience in operational data management, inventory tracking, KPI reporting, and production metrics analysis.

**Skills:** Python · Pandas · NumPy · SQL · Power BI · DAX · Power Query · Excel

📧 gagantiwari333@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/gagan-tiwari-648b2b375)

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If you found this project helpful, feel free to star the repository!
