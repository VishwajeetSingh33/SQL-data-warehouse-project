# SQL Data Warehouse & Analytics Project

[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![T-SQL](https://img.shields.io/badge/T--SQL-Data%20Warehousing-0078D4?style=for-the-badge)](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
[![ETL & Modeling](https://img.shields.io/badge/Architecture-ETL%20%7C%20Data%20Modeling-2E8B57?style=for-the-badge)](#architecture--overview)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

## Overview

An end-to-end **SQL Data Warehouse and Sales Analytics** project built with **SQL Server**, covering database initialization, ETL workflows, dimensional data modeling, exploratory data analysis, trend & customer segmentation queries, and analytical reporting.

---

## Key Highlights

* **Database Setup & Initialization:** Automated database creation and bulk loading from raw CSV files using `00_init_database.sql`, paired with a guided setup guide for both Windows and macOS (including fixes for common installation/connection issues).
* **ETL & Data Modeling:** Structured staging, transformation, and loading workflows designed for clean analytical querying and scalable reporting.
* **Step-by-Step Analytics:** Progressive SQL scripts moving from foundational sales exploration to deeper trend analysis, customer/product segmentation, and two full analytical reports.
* **Self-Contained Assets:** Includes ready-to-use datasets (backup and CSV formats), project roadmaps/notes, and ordered SQL scripts.

---

## Repository Structure

```text
sql-data-analytics-project/
├── 00_setup/               # Windows & Mac SQL Server setup guide + common error fixes
│   └── 00_init_database.sql # Builds the database and loads data from CSV files
├── 01_datasets/            # Raw/processed datasets (database backup & CSV files)
├── csv-files/              # Source CSV files to build the database from scratch
├── 02_docs/                # Project roadmap, architecture notes & documentation
└── 03_scripts/             # Ordered SQL queries for exploration, segmentation & reports
```

---

## Getting Started

### 1. Prerequisites
* **Microsoft SQL Server** (Developer / Express Edition) and **SQL Server Management Studio (SSMS)** or **Azure Data Studio**.
* Check `00_setup/` for step-by-step installation instructions on **Windows** and **macOS**, along with solutions to common setup errors.

### 2. Clone the Repository
```bash
git clone [https://github.com/your-username/SQL-data-warehouse-project.git](https://github.com/your-username/SQL-data-warehouse-project.git)
cd SQL-data-warehouse-project
```

### 3. Initialize the Database
1. Open `00_setup/00_init_database.sql` in your SQL client.
2. Verify the file paths pointing to your CSV files in `csv-files/` or `01_datasets/`.
3. Execute the script to create the database and populate the tables.

### 4. Run Analytical Queries
1. Review the roadmap and notes in `02_docs/`.
2. Run the scripts in `03_scripts/` in sequence to explore sales performance, trends, customer/product segments, and final analytical reports.


---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Author

**Vishwajeet Singh**  
Data Analyst & Business Analyst  
[LinkedIn](https://www.linkedin.com/in/vishburnziee) • [Email](mailto:Vishwajeetcr34@gmail.com)


    
