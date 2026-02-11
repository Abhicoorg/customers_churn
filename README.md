# Customer Dataset ETL Pipeline

This project performs an ETL (Extract, Transform, Load) process on a Kaggle customer dataset using Python and Pandas.

---

## ETL Steps

### 1. Extract
Load the raw dataset from Kaggle CSV.

### 2. Setup
Create project folders:
- raw/
- processed/
- output/

### 3. Clean
Remove:
- Missing values
- Duplicate records

### 4. Standardize
- Clean column names (lowercase, underscores)
- Fix data types (numeric, text)

### 5. Transform
Create derived columns:
- margin = profit / sales
- segment/high-value flags

### 6. Split
Separate dataset into:
- customers
- orders
- products

### 7. Load
- Export processed data as CSV files
- Store tables in SQLite database

### 8. Validate
Check and compare row counts before and after transformation.

---


