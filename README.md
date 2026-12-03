# virtualworks-task1-data-cleaning

TASK 1: DATA CLEANING & STRUCTURAL VALIDATION
=============================================

OVERVIEW
--------
This submission covers Task 1 (Data Cleaning & Structural Validation) for the VirtualWorks Data Analytics Internship using Microsoft Excel on Data Cleaning Start.xlsx (Sheet1 (2)).

FILES INCLUDED
--------------
1. Data Cleaning Start.xlsx - Original unmodified raw source workbook
2. Data_Cleaning_Completed_Task1.xlsx - Cleaned workbook containing Cleaned_Data, Cleaning_Log, Validation_Summary, and Raw_Backup tabs
3. README.txt / README.md - Cleaning methodology, audit log, and structural validation summary

CLEANING LOG & DECISIONS
------------------------
Step 1 | Affected Area: Column A & Top Blank Row
- Issue Found: Empty leading column (Unnamed: 0) and offset blank row above headers in Sheet1 (2).
- Action Taken: Deleted empty leading column and promoted row 2 headers to row 1.
- Reason: Establish a clean tabular structure for filtering, sorting, and formulas.

Step 2 | Affected Area: All Columns (Rows 1-31)
- Issue Found: 3 exact duplicate transaction rows (THE GOLDMAN SACHS GROUP, INC. on 2023-05-30; COSTCO WHOLESALE CORPORATION and MCDONALD'S CORPORATION on 2023-05-31).
- Action Taken: Removed exact duplicate rows, reducing record count from 31 to 28 unique transactions.
- Reason: Prevent double-counting revenue, profit, and transaction counts.

Step 3 | Affected Area: Contact Column
- Issue Found: Leading/trailing spaces, multiple internal spaces, and inconsistent casing (e.g., Bill SmITH, jaylynn   napp).
- Action Taken: Applied =PROPER(TRIM(CLEAN(SUBSTITUTE(C2, CHAR(160), " ")))) and pasted values across all 28 records.
- Reason: Standardize text formatting while keeping the raw source file untouched.

Step 4 | Affected Area: Payment Column
- Issue Found: 2 rows missing payment method (NETFLIX, INC. and THE PROCTER & GAMBLE COMPANY).
- Action Taken: Replaced blank Payment values with "Unknown".
- Reason: Preserve complete transaction rows while making missing categorical entries explicit.

Step 5 | Affected Area: Revenue & Profit Margin Columns
- Issue Found: 2 rows missing Revenue (THE PROCTER & GAMBLE COMPANY and EXXON MOBIL CORPORATION); static/blank Profit Margin values.
- Action Taken: Kept missing Revenue blank without fabricating figures; used dynamic formula =IF(AND(ISNUMBER(F2),F2>0),G2/F2,"") for Profit Margin.
- Reason: Maintain financial integrity without guessing missing sales figures and prevent division-by-zero errors.

Step 6 | Affected Area: Date, Revenue, Profit, Profit Margin Columns
- Issue Found: Inconsistent display formats across dates, numbers, and percentages.
- Action Taken: Formatted Date as YYYY-MM-DD, Revenue & Profit as USD currency ($#,##0.00), and Profit Margin as percentage (0.0%).
- Reason: Standardize data types and display units across the dataset.

VALIDATION SUMMARY
------------------
- Raw Transaction Rows (excl. header): 31
- Duplicate Rows Removed: 3
- Cleaned Unique Transaction Rows: 28
- Populated Revenue Records: 26 (Missing Revenue Records: 2)
- Total Cleaned Revenue: $129,332.50 (Mean across 26 populated rows: $4,974.33)
- Total Cleaned Profit: $28,845.00 (Mean across 28 rows: $1,030.18)
- Mean Profit Margin (across 26 populated rows): 21.9%
- Privacy Check: Confirmed no private or sensitive personal data is included in this public repository.
