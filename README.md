# Superstore Sales Dataset – Data Cleaning

### Data Analytics Winter Internship | Week 1: Find and Clean the Data

**Author:** Tanisha Salian  
**Project:** Superstore Sales Data Cleaning  
**Tool Used:** Microsoft Excel  
**Dataset Source:** Kaggle – Superstore Sales Dataset by Rohit Sahoo

---

## 1. Project Overview

This project focuses on cleaning and preparing the Superstore Sales Dataset as part of the Week 1 assignment of the Data Analytics Winter Internship.

The objective of this task was to improve the quality, consistency, and reliability of raw retail sales data using Microsoft Excel. Various Excel features and formulas were applied to identify missing values, verify duplicate records, correct inconsistent entries, standardise formats, and remove unnecessary spaces.

The cleaned dataset is intended to support further analysis of sales performance, customer purchasing patterns, product profitability, and regional trends.

## 2. Dataset Description

The Superstore Sales Dataset contains retail sales information from a global superstore over a period of four years.

- **Number of Records:** Approximately 9,800
- **Number of Columns:** 18
- **Data Type:** Retail and Sales Data
- **Source:** Kaggle – Rohit Sahoo

The dataset includes information related to customer orders, shipping methods, product categories, customer segments, geographical locations, order dates, product names, sales, and profit.

## 3. Tools and Technologies

- **Microsoft Excel:** Used for data inspection, cleaning, formatting, and handling inconsistencies.
- **Excel Formulas:** TRIM formula used to remove unnecessary spaces.
- **Find and Replace:** Used to identify and correct inconsistent Customer ID capitalization.
- **Remove Duplicates:** Used to verify duplicate records.

## 4. Data Cleaning Process

The following cleaning activities were performed:

### 4.1 Duplicate Records Verification
- Used the Remove Duplicates feature in Excel to check for duplicate records.
- No exact duplicate rows were found in the original dataset.
- Therefore, no records were deleted.

### 4.2 Missing Values Identification
- Used the Find feature (Ctrl + F) in Excel to locate blank cells.
- Identified 11 missing values in the Postal Code column.
- Kept the cells blank because the correct postal code information could not be verified.
- No assumed or unverified values were entered.

### 4.3 Correcting Inconsistent Customer IDs

Used the Find and Replace feature to correct capitalization inconsistencies in three Customer IDs.

| Original Value | Corrected Value |
|---|---|
| Dl-13600 | DL-13600 |
| Co-12640 | CO-12640 |
| Dp-13240 | DP-13240 |

### 4.4 Standardising Number Formats
- Checked the Sales and Profit columns.
- Applied a consistent Number format with two decimal places.
- Improved readability and consistency of numerical values.

### 4.5 Standardising Date Formats
- Checked the Order Date and Ship Date columns.
- Applied consistent date formatting using Excel's date-formatting options.
- Improved date readability and made sorting and filtering easier.

### 4.6 Removing Unnecessary Spaces
- Checked the Product Name column for unnecessary spaces.
- Used the TRIM formula in a helper column to remove extra spaces.
- Copied the cleaned results back into the original column using Paste Special → Values.

## 5. Key Data Quality Improvements

The cleaning process resulted in the following improvements:

- Verified the dataset for exact duplicate records.
- Identified 11 missing Postal Code values and retained them without entering unverified information.
- Corrected three inconsistent Customer IDs.
- Standardised Sales and Profit number formats.
- Standardised Order Date and Ship Date formats.
- Removed unnecessary spaces from Product Name entries.

## 6. Questions for Further Analysis

The cleaned dataset can be used to investigate the following business questions:

1. Which product category contributes the most to total sales?
2. Which region generates the highest and lowest profit?
3. Which individual products are the most and least profitable?
4. Which customer segment contributes the highest revenue?
5. How do monthly sales and profit trends change throughout the year?

These questions provide a foundation for further exploratory data analysis and business insights.

## 7. Project Outcome

The dataset was successfully inspected and cleaned using Microsoft Excel. The cleaning process improved data consistency, readability, and overall organisation.

The cleaned dataset is now better prepared for further analysis and can be used to explore sales performance, customer segments, product profitability, and regional trends.

## 8. Repository Contents

This repository contains the project files associated with the Week 1 data-cleaning assignment:

- **Cleaned Excel Dataset:** Final dataset after performing the cleaning activities.
- **Project Report:** Detailed documentation of the dataset, objectives, cleaning methods, and screenshots.
- **README.md:** Overview of the project, tools used, and data-cleaning process.

---

**Project completed as part of the Data Analytics Winter Internship.**

**Author:** Tanisha Salian
