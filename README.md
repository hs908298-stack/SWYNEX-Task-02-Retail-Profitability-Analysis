# Retail Profitability Analysis – SWYNEX Internship Task 02

## Project Overview
This project analyzes a simulated retail transaction dataset to evaluate sales performance, gross profit, gross margin, and return rate across different months, regions, and product categories.

The analysis was performed using Python (Pandas) in Google Colab, with the final results documented in an Excel workbook.

## Dataset
- Source: SWYNEX-provided simulated retail dataset
- Original records: 525
- Records after duplicate removal: 500
- Final valid records: 483
- Date range: January–May 2026

## Key Business Metrics

| Metric | Result |
|---|---:|
| Net Sales | 699,180.00 |
| Cost of Goods Sold | 454,517.12 |
| Gross Profit | 244,662.88 |
| Gross Margin | 34.99% |
| Return Rate | 8.07% |
| Valid Transactions | 483 |

*Currency units were not specified in the supplied dataset.*

## Analysis Performed
- Data preparation and validation
- Duplicate record removal
- Missing price and invalid date handling
- Monthly sales and gross profit analysis
- Category-wise profitability analysis
- Region-wise profitability analysis
- Gross margin and return rate calculations
- Reconciliation of sales and profit totals

## Data Cleaning Summary
- 25 exact duplicate rows removed.
- 10 invalid dates identified.
- 8 missing unit prices identified after duplicate removal.
- 1 record overlapped between the invalid-date and missing-price exclusions.
- 483 valid records retained for analysis.

## Validation
- 13 data and reconciliation checks passed.
- 3 official validation test cases passed.
- Monthly, regional, and category-level totals reconciled with overall results.

## Assumptions and Limitations
- Only the supplied synthetic practice dataset was used.
- Returned transactions were excluded from net sales, cost, and gross profit calculations.
- Missing unit prices and invalid dates were excluded from financial analysis.
- Negative quantity rejection was used as a documented project-defined validation assumption; it was not specified in the supplied Dataset Guide.
- Findings represent simulated data and should not be interpreted as actual business performance.

## Tools Used
- Python
- Pandas
- Google Colab
- Microsoft Excel
- GitHub

## Project Deliverables
- Retail profitability analysis workbook
- Data validation evidence
- Official validation test results
- Jupyter Notebook containing the analysis
- Project documentation

## Conclusion
The analysis produced total net sales of 699,180.00 and gross profit of 244,662.88, with an overall gross margin of 34.99%. Monthly, regional, and category-level results were reconciled successfully.

**Project:** SWYNEX Data Analyst Internship – Task 02  
**Focus:** Retail Sales and Profitability Analysis
