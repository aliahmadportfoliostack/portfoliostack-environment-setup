# PortfolioStack – Environment Setup Guide

Welcome!  
This folder helps you set up a local environment for all PortfolioStack portfolio projects.  
You will install a few tools and verify that everything works using the included example database.

---

## 1. Watch Lesson 0 – Environment Setup
Start by watching **Lesson 0 – Environment Setup** in your PortfolioStack course.  
It walks you through every step in this guide and shows how to install, configure, and test your environment.

---

## 2. Tools You Will Need
Install the following tools (either from the `_0 Installers` folder or download the latest versions online):

- **Visual Studio Code** – editor for SQL and Python  
- **Python** – runs DuckDB scripts  
- **DuckDB** – local analytics database  
- **DBeaver** – visual database browser  

---

## 3. Install Python Packages
Open VS Code, go to **Terminal**, and run:

```bash
pip install --upgrade duckdb pandas pyarrow faker openpyxl
```

---

## 4. Verify Installation in Python
Run this in the VS Code terminal:

```bash
python - << "PY"
import duckdb
con = duckdb.connect("setup_example.duckdb")
print("DuckDB:", duckdb.__version__)
print(con.sql("SHOW TABLES"))
print(con.sql("SELECT * FROM raw_customers"))
con.close()
PY
```

You should see:
- A DuckDB version printed  
- A table list including `raw_customers`  
- A few rows from that table  

---

## 5. Enable SQL in VS Code (SQLTools)
1. In VS Code, open the **Extensions** view (`Ctrl + Shift + X`).  
2. Search and install:  
   - `SQLTools`  
   - `SQLTools DuckDB Driver`  
3. Press `Ctrl + Shift + P` → choose **SQLTools: New Connection** → select **DuckDB**.  
4. Browse to `setup_example.duckdb` and connect.  
5. Open a `.sql` file and click **Run Query** to view results inside VS Code.  

---

## 6. Preview the Database in DBeaver
1. Open **DBeaver → Database → New Connection → DuckDB**  
2. Browse to `setup_example.duckdb` (this folder)  
3. Expand **Tables → raw_customers → Data** to view the table content  

---

## 7. Test a Query in Python
Run a simple query to confirm the database is accessible:

```bash
python - << "PY"
import duckdb
con = duckdb.connect("setup_example.duckdb")
result = con.sql("SELECT COUNT(*) AS total_customers FROM raw_customers").fetchdf()
print(result)
con.close()
PY
```

You should see a row count confirming that the table is accessible.

---

## 8. You Are Ready
Congratulations!  
Your local environment is fully set up and verified.  
You can now begin learning through PortfolioStack projects.
