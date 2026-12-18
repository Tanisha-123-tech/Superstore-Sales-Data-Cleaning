# Superstore Sales Dataset – Data Cleaning

### Data Analytics Winter Internship | Week 1: Find and Clean the Data
**Author:** Tanisha Salian  
**Project:** Superstore Sales Data Cleaning  
**Tool Used:** Microsoft Excel  
**Dataset Source:** Kaggle – Superstore Sales Dataset by Rohit Sahoo

---

## 1. Project Overview

This project focuses on cleaning and preparing the Superstore Sales Dataset as part of Week 1 of the Data Analytics Winter Internship.

The primary objective was to improve the quality, consistency, and reliability of raw retail sales data using Microsoft Excel. Various Excel features and formulas were used to identify missing values, verify duplicate records, correct inconsistent entries, standardise numerical and date formats, and remove unnecessary spaces.

The cleaned dataset provides a reliable foundation for further sales analysis and understanding customer purchasing patterns, product performance, and geographical sales trends.

## 2. Dataset Description

The Superstore Sales Dataset contains retail sales information from a global superstore over a period of four years.

- **Number of Records:** Approximately 9,800
- **Number of Columns:** 18
- **Data Type:** Retail and Sales Data
- **Source:** Kaggle – Rohit Sahoo

The dataset includes information about customer orders, shipping methods, product categories, customer segments, geographical locations, order dates, product names, and sales amounts.

## 3. Tools and Technologies

- **Microsoft Excel:** Used for data inspection, cleaning, and formatting.
- **Find and Replace:** Used to correct inconsistent capitalization in Customer IDs.
- **Remove Duplicates:** Used to verify duplicate records.
- **TRIM Formula:** Used to remove unnecessary spaces from product names.
- **Number and Date Formatting:** Used to maintain consistent data formats.

## 4. Data Cleaning Process

The following data-cleaning activities were performed:

### 4.1 Duplicate Records Verification
- Used the Remove Duplicates feature in Excel to check for duplicate records.
- No exact duplicate rows were found in the original dataset.
- No records were deleted.

### 4.2 Missing Values Identification
- Used the Find feature (Ctrl + F) in Excel to locate blank cells.
- Identified 11 missing values in the Postal Code column.
- Retained the blank cells because the correct postal code information could not be verified.
- No assumed or unverified values were entered.

### 4.3 Correcting Inconsistent Customer IDs

Used the Find and Replace feature to correct capitalization inconsistencies in three Customer IDs.

| Original Value | Corrected Value |
|---|---|
| Dl-13600 | DL-13600 |
| Co-12640 | CO-12640 |
| Dp-13240 | DP-13240 |

### 4.4 Standardising Number Formats
- Checked the Sales column.
- Applied a consistent Number format with two decimal places.
- Improved readability and consistency of numerical values.

### 4.5 Standardising Date Formats
- Checked the Order Date and Ship Date columns.
- Applied consistent date formatting using Excel's date-formatting options.
- Improved readability and made sorting and filtering easier.

### 4.6 Removing Unnecessary Spaces
- Checked the Product Name column for unnecessary spaces.
- Used the TRIM formula in a helper column to remove extra spaces.
- Copied the cleaned results back into the original column using Paste Special → Values.

## 5. Key Data Quality Improvements

The cleaning process resulted in the following improvements:

- Verified the dataset for exact duplicate records.
- Identified 11 missing Postal Code values and retained them without entering unverified information.
- Corrected three inconsistent Customer IDs.
- Standardised the Sales number format to two decimal places.
- Standardised Order Date and Ship Date formats.
- Removed unnecessary spaces from Product Name entries.

## 6. Questions for Further Analysis

The cleaned dataset can be used to investigate the following business questions:

1. Which product category contributes the most to total sales?
2. Which city generates the highest and lowest sales?
3. Which individual products generate the highest and lowest sales?
4. Which customer segment contributes the highest revenue?
5. How do monthly sales trends change throughout the year?

These questions provide a foundation for further exploratory data analysis and business insights.

## 7. Project Outcome

The dataset was successfully inspected and cleaned using Microsoft Excel. The cleaning process improved data consistency, readability, and overall organisation.

The final dataset is better prepared for further analysis of sales performance, product demand, customer segments, geographical sales distribution, and monthly sales trends.

## 8. Repository Contents

This repository contains the following project files:

- **Cleaned Excel Dataset:** Final dataset after performing the cleaning activities.
- **Internship Report:** Documentation of the dataset, objectives, cleaning methods, and before-and-after screenshots.
- **README.md:** Overview of the project, tools used, and data-cleaning process.

---

**Project completed as part of the Data Analytics Winter Internship – Week 1 Assignment.**

**Author:** Tanisha Salian

