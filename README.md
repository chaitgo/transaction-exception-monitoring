# Transaction Exception Monitoring Dashboard

An interactive Tableau dashboard designed to monitor transaction exceptions, identify high-value and destination-related risk indicators, and prioritize transactions requiring review.

## Dashboard Preview

![Transaction Exception Monitoring Dashboard](transaction-exception-monitoring.png)

## Project Overview

This project transforms transaction-level financial data into an executive monitoring dashboard focused on exception detection, risk indicators, and review prioritization.

The dashboard combines KPI monitoring with analytical visualizations to help users quickly identify transactions requiring attention and understand the distribution and concentration of exceptions.

## Dataset

The analysis contains **1,048,575 transaction records** with fields covering:

- Transaction ID
- Account Number
- Account Name
- Transaction Amount
- Transaction Mode
- Transaction Type
- Transaction Date
- Transaction Source
- Transaction Destination
- Destination Conflict Flag
- High Value Flag
- Destination Concentration Flag
- Exception Score
- Review Priority

## Exception Monitoring Framework

Transactions are evaluated using three exception controls:

1. **High Value Flag**
2. **Destination Conflict Flag**
3. **Destination Concentration Flag**

These controls are combined into an **Exception Score**.

| Exception Score | Interpretation |
|---|---|
| 0 | No exception |
| 1 | Review |
| 2 | Priority Review |
| 3 | Critical Review |

Transactions with an exception score greater than zero are classified as requiring review.

## Key Performance Indicators

The dashboard tracks:

- **Total Transactions**
- **Total Transaction Value**
- **Transactions Requiring Review**
- **Review Rate**
- **Value Under Review**
- **High Value Exceptions**
- **Destination Conflicts**
- **Destination Concentration**
- **Critical Review Cases**

### Key Results

- **1,048,575** total transactions
- **14.43T** total transaction value
- **20,391** transactions requiring review
- **1.94%** review rate
- **650.46B** value under review
- **10,486** high-value exceptions
- **7,924** destination conflict exceptions
- **4,368** destination concentration exceptions
- **22** critical review cases

## Dashboard Visualizations

### Monthly Exception Volume

Tracks exception activity over time to identify changes in transaction exception volume.

### Exception Severity Breakdown

Shows the distribution of transactions across exception severity scores.

### Review Priority Distribution

Breaks reviewed transactions into:

- Review
- Priority Review
- Critical Review

### Destination Concentration

Highlights destinations with the highest transaction activity to support concentration-risk monitoring.

## Tableau Calculations

The dashboard uses calculated fields for key monitoring metrics, including:

- Review Rate
- Transactions Requiring Review
- Value Under Review
- High Value Exceptions
- Destination Conflicts
- Destination Concentration
- Critical Review Cases
- Total Transaction Value

## Tools & Technologies

- **Tableau Public** — Dashboard development and visualization
- **Python** — Data preparation, exception logic, and exploratory analysis
- **Microsoft Excel** — Source data handling
- **Calculated Fields** — KPI and exception-score development

## Skills Demonstrated

- Data analysis
- Financial risk monitoring
- Exception detection
- KPI development
- Data visualization
- Dashboard design
- Risk prioritization
- Tableau calculated fields
- Transaction-level analysis
- Executive reporting

## Repository Contents

| File | Description |
|---|---|
| `SFinD_Finance Risk.twb` | Tableau workbook containing the dashboard, worksheets, calculations, and visualizations |
| `transaction-exception-monitoring.png` | Final dashboard preview |

> **Note:** The source transaction dataset is not included in this repository because of its large file size. The Tableau workbook references the source data used during development.

## Project Objective

The objective of this project is to convert large-scale transaction data into an actionable monitoring framework that enables users to identify exceptions, quantify exposure under review, assess risk concentration, and prioritize transactions for further investigation.
