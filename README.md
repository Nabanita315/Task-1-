# Customer Personality Analysis: Data Cleaning and Preprocessing

## Project Overview

This project performs structured data cleaning and preprocessing on a customer personality dataset containing demographic, household, purchasing, campaign-response, and complaint attributes. The objective is to convert the source data into a consistent, analytically reliable, and well-documented dataset that can support subsequent exploratory analysis, customer segmentation, behavioral modeling, and campaign optimization.

The primary data quality requirements addressed in this project are missing-value treatment, data-type normalization, header standardization, duplicate detection, date parsing, and transparent handling of anomalous observations. The original records remain preserved so that cleaning decisions can be audited without compromising traceability.

## Analytical Objectives

- Assess the completeness, uniqueness, consistency, and validity of customer-level records.
- Standardize column names and categorical values for downstream analytical tools.
- Impute missing income observations using a robust central-tendency measure.
- Convert customer enrollment dates into native date values.
- Identify potential outliers and implausible observations without silently modifying source evidence.
- Produce a cleaned analytical dataset accompanied by a data-quality report and cleaning log.

## Dataset Description

The dataset contains **2,240 customer records** and **29 variables**. It includes:

| Dimension | Representative Attributes |
|---|---|
| Demographics | `ID`, `Year_Birth`, `Education`, `Marital_Status`, `Income` |
| Household Composition | `Kidhome`, `Teenhome` |
| Customer Lifecycle | `Dt_Customer`, `Recency` |
| Product Expenditure | Wine, fruit, meat, fish, sweet, and gold product spending |
| Purchasing Behavior | Deals, web, catalog, and store purchase counts |
| Digital Engagement | Monthly website visits |
| Campaign Activity | Campaign acceptance flags and final campaign response |
| Customer Feedback | Complaint indicator |

The source dataset is stored in tab-separated CSV format and is also provided as an Excel workbook.

## Repository Files

| File | Description |
|---|---|
| `marketing_campaign.csv` | Raw tab-separated source dataset containing 2,240 observations and 29 variables. |
| `Customer_Personality_Analysis.xlsx` | Original dataset in Excel format. |
| `Customer_Personality_Analysis_Cleaned.xlsx` | Preserved source data and cleaned analytical data, with quality documentation. |

## Cleaning Methodology

The preprocessing workflow applies deterministic, auditable transformations while preserving potentially sensitive or uncertain values for expert review.

### 1. Record and Key Validation

- Verified that the dataset contains 2,240 unique customer records.
- Checked for exact duplicate rows: **0 duplicates found**.
- Checked the `ID` field for key uniqueness: **0 duplicate IDs found**.

### 2. Missing-Value Treatment

- Detected **24 missing values** in the `Income` variable.
- Replaced missing values with the median income of the non-missing observations.
- Median income used for imputation: **51,381.5**.
- Median imputation was selected to reduce sensitivity to extreme income values.

### 3. Header Standardization

All 29 column names were normalized to lowercase snake_case. For example:

- `Year_Birth` → `year_birth`
- `Dt_Customer` → `dt_customer`
- `Marital_Status` → `marital_status`
- `NumWebPurchases` → `num_web_purchases`

### 4. Data-Type and Date Validation

- Confirmed that numeric fields are numerically typed.
- Parsed all 2,240 `Dt_Customer` values using a day-month-year interpretation.
- Stored customer enrollment dates as Excel date values and displayed them as `dd-mm-yyyy`.
- Applied surrounding-whitespace trimming to categorical text fields.

### 5. Categorical Consistency Review

The following uncommon marital-status labels were not remapped because no authoritative mapping was available:

- `Absurd`: 2 records
- `Alone`: 3 records
- `YOLO`: 2 records

These values remain in the cleaned dataset for traceability and should be reviewed before categorical encoding or statistical modeling.

### 6. Outlier and Anomaly Review

Potential anomalies were flagged but not deleted or transformed.

| Issue | Detection Method | Records |
|---|---:|---:|
| Implausible birth years | Birth year earlier than 1920 | 3 |
| High income values | 1.5× IQR upper fence of 118,350.5 | 8 |

The extreme income observations include a maximum reported income of 666,666. These values should be validated against the source before inferential analysis or model training.

## Cleaned Workbook Structure

`Customer_Personality_Analysis_Cleaned.xlsx` contains five worksheets:

| Worksheet | Purpose |
|---|---|
| `Raw_Data` | Unmodified imported source data. |
| `Cleaned_Data` | Normalized analytical dataset with income imputation and standardized headers. |
| `Summary` | Executive-level before-and-after data-quality metrics. |
| `Data_Quality_Check` | Detailed findings and records requiring manual review. |
| `Cleaning_Log` | Sequential audit trail of cleaning operations and decisions. |

## Data Quality Outcome

| Metric | Before | After |
|---|---:|---:|
| Customer records | 2,240 | 2,240 |
| Columns | 29 | 29 |
| Missing income values | 24 | 0 |
| Exact duplicate rows | 0 | 0 |
| Duplicate customer IDs | 0 | 0 |
| Parsed customer dates | 0 | 2,240 |
| Suspicious birth years retained | — | 3 |
| High-income outliers retained | — | 8 |

No records were removed. The cleaned dataset therefore preserves the original customer population while resolving the identified missing-income and date-format issues.

## Usage

Open `Customer_Personality_Analysis_Cleaned.xlsx` and use the `Cleaned_Data` worksheet for downstream analysis. The `Raw_Data` worksheet should be used only for source comparison and data provenance.

For analytical workflows in Python or R, import `marketing_campaign.csv` as the raw source or `Cleaned_Data` from the Excel workbook as the analytical extract. Recommended preprocessing steps for modeling include:

- Encoding categorical variables such as `education` and `marital_status`.
- Scaling high-magnitude numeric features where required by the algorithm.
- Reviewing rare categorical labels and implausible birth years.
- Evaluating outlier sensitivity and transformation requirements.
- Creating derived features such as customer age, household size, or total product expenditure.

## Limitations and Governance

- Median imputation assumes that the missing income mechanism does not introduce systematic bias; this assumption should be validated during modeling.
- Birth-year and income anomalies were retained because the source did not provide a verified correction.
- Rare marital-status labels were retained without semantic reassignment.
- The cleaned workbook documents the preprocessing performed but does not establish the data as statistically representative or suitable for a specific model.
- Analysts should preserve the raw-data copy and version any derived transformations for reproducibility.

## Tools and Formats

- **Source format:** Tab-separated CSV
- **Analytical format:** Microsoft Excel workbook
- **Primary capabilities:** Data profiling, missing-value imputation, date parsing, duplicate detection, outlier review, and cleaning documentation
