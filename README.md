# Layoffs Data Cleaning with MySQL

## Overview
This is my first data project for my portfolio. I took a raw dataset of company layoffs and cleaned it using only SQL (MySQL). Raw data is usually messy, so before anyone can analyze it, it needs to be fixed first: duplicates, inconsistent spelling, wrong data types, and missing values.

The goal of this project is to turn the raw `layoffs` data into a clean table that is ready for analysis.

## Dataset
- **File:** [data/layoffs.csv](data/layoffs.csv)
- **Source:** https://github.com/AlexTheAnalyst/MySQL-YouTube-Series/blob/main/Portfolio%20Project%20-%20Data%20Cleaning.sql
- **Size:** 2,361 rows and 9 columns (before cleaning)

| Column | Description |
|---|---|
| `company` | Name of the company |
| `location` | City where the layoff happened |
| `industry` | Industry the company belongs to |
| `total_laid_off` | Number of employees laid off |
| `percentage_laid_off` | Percentage of the company's workforce laid off |
| `date` | Date of the layoff |
| `stage` | Funding stage of the company (e.g. Post-IPO, Series B) |
| `country` | Country of the company |
| `funds_raised_millions` | Funds raised by the company, in millions (USD) |

## Tools Used
- MySQL
- MySQL Workbench

## Cleaning Process
The full code is in [`sql/Data_Cleaning_Project.sql`](sql/Data_Cleaning_Project.sql). I followed 4 main steps:

1. Remove duplicates
2. Standardize the data
3. Handle null and blank values
4. Remove unneeded rows and columns

### Step 0: Create a staging table
I never clean the raw table directly. First I created `layoffs_staging` as a copy of `layoffs` and did all my work there, so the original data stays safe if I make a mistake.

### Step 1: Remove duplicates
The table has no unique ID column, so I used `ROW_NUMBER()` with `PARTITION BY` on all the columns to find duplicate rows. Any row with `row_num > 1` is a duplicate.

MySQL does not let you `DELETE` directly from a CTE, so I created a second staging table, `layoffs_staging2`, with an extra `row_num` column. I inserted the data with the row numbers into it, and then deleted all rows where `row_num > 1`.

I checked the result using the company `Casper`, which had duplicate rows.

### Step 2: Standardize the data
- **Trimmed extra spaces** in the `company` column using `TRIM()`.
- **Merged similar industry labels.** Variations like `Crypto`, `Crypto Currency` and `CryptoCurrency` were all changed to `Crypto`.
- **Fixed the country column.** `United States.` had a trailing period, so I removed it with `TRIM(TRAILING '.' FROM country)`.
- **Converted the date.** The `date` column was stored as text, so I used `STR_TO_DATE(date, '%m/%d/%Y')` to convert the format, and then used `ALTER TABLE ... MODIFY COLUMN` to change the data type to `DATE`.

### Step 3: Handle null and blank values
- Changed blank industry values (`''`) to `NULL` so they are easier to handle.
- Filled in missing industries with a **self join**. If a company had the industry filled in on another row, I copied it to the row where it was missing. For example, I checked `Bally's` this way.
- Some rows can't be filled this way because there is no other row for that company to copy from, so those stay `NULL`.

### Step 4: Remove unneeded rows and columns
- Deleted rows where **both** `total_laid_off` and `percentage_laid_off` are `NULL`. These rows have no layoff information at all, so they are not useful for analysis.
- Dropped the helper column `row_num`, because I only needed it to find duplicates.

## Results
| | Rows |
|---|---|
| Before cleaning (`layoffs`) | 2,361 |
| After cleaning (`layoffs_staging2`) | 1,995 |

## Repository Structure
```
├── data/
│   └── layoffs.csv                  # raw dataset
├── sql/
│   └── Data_Cleaning_Project.sql    # full cleaning script
└── README.md
```

## How to Run
1. Create a schema in MySQL Workbench (for example `world_layoffs`).
2. Import `data/layoffs.csv` into the schema as a table called `layoffs` (use the Table Data Import Wizard).
3. Open `sql/Data_Cleaning_Project.sql` and run it step by step, not all at once, so you can check the output of each step.
4. The final clean data is in the `layoffs_staging2` table.

## What I Learned
- Always work on a copy (staging table) and never on the raw data
- Using window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`) and CTEs to find duplicates
- Cleaning text with `TRIM()`, `LIKE` and `UPDATE`
- Converting text to a proper date type with `STR_TO_DATE()` and `ALTER TABLE`
- Using a self join to fill in missing values
- Deciding which rows and columns are actually useful for the analysis

## Author
**Muhammad Haziq Fahmi bin Abdullah**
Mathematics student, Universiti Teknologi Malaysia (UTM)
https://github.com/scinxi | www.linkedin.com/in/haziqfahmiabdullah 

Based on [Alex The Analyst's Learn SQL Beginner to Advanced in Under 4 Hours](https://www.youtube.com/watch?v=OT1RErkfLNQ&t=10822s).
