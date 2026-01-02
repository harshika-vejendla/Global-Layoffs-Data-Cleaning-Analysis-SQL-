# 📉 Global Layoffs Data Cleaning & Analysis (SQL)

## Project Overview
This project focuses on cleaning, standardizing, and analyzing global layoffs data using SQL to make it reliable for business reporting and decision-making. Real-world public datasets are often inconsistent and messy; this project transforms raw data into an analysis-ready format suitable for dashboards and trend analysis.

---

## Business Problem
Organizations analyze layoffs data to understand:
- Workforce trends across industries and geographies
- Economic slowdowns and market corrections
- Risk signals for workforce planning and investment decisions

The raw layoffs dataset contains:
- Inconsistent date formats
- Duplicate records
- Missing and NULL values
- Non-standardized company, industry, and country fields
- Mixed data types that prevent accurate aggregation

Without proper cleaning, insights derived from this data would be unreliable or misleading.

---

## Solution Approach

### Data Cleaning
- Standardized date formats using `STR_TO_DATE`
- Normalized inconsistent delimiters (`/` vs `-`)
- Removed duplicate records
- Handled NULL and blank values
- Standardized categorical fields (company, industry, country)

### Data Validation
- Verified row counts before and after transformations
- Identified invalid or incomplete records
- Ensured correct data types for analytical use cases

### Exploratory Data Analysis (EDA)
- Layoffs trends by year and month
- Companies and industries most impacted
- Country-level layoffs distribution
- Identification of peak layoff periods

---

##  SQL Stack & Technical Skills
* **Database:** MySQL
* **Data Cleaning Techniques:**
    * **CTEs & Window Functions:** Used `ROW_NUMBER()` to identify and remove duplicate records.
    * **Staging Tables:** Implemented a multi-step staging process to protect raw data integrity.
    * **Data Standardization:** Used `TRIM`, `TRAILING`, and `UPDATE` statements to unify inconsistent naming (e.g., "United States" vs "United States.").
    * **Date Conversion:** Converted text-based date strings into `DATE` objects using `STR_TO_DATE` for time-series analysis.
    * **Null Handling:** Populated missing industry data by performing self-joins on companies with existing records.
* **EDA Techniques:**
    * **Aggregations:** `SUM`, `AVG`, `MIN/MAX` to find totals by company, industry, and country.
    * **Time Series:** Used `SUBSTRING` and `GROUP BY` to create rolling totals of layoffs over months and years.
    * **Ranking:** Created complex queries using multiple CTEs to rank the top 5 companies per year by layoff volume.

