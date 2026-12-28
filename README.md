# Loan Default & Financial Risk Analytics Dashboard

Power BI dashboard analyzing loan defaults, applicant demographics, and 2013–2018 risk trends.
Includes YoY/YTD loan shifts, credit score breakdowns, and income-bracket risk tracking.

## Overview

This project presents a 3-page interactive Power BI report designed to evaluate lending portfolios, borrower profiles, and year-over-year default dynamics from 2013 to 2018.

## Pages & Key Visuals

### 1. Loan Default & Overview
- **Loan Amount by Purpose:** Compares total loan volume across Home (6,545M), Business (6,522M), Education (6,511M), Auto (6,501M), and Other (6,498M).
- **AVG Income by Employment Type:** Tracks average income across Full-time (82,890), Self-employed (82,447), Part-time (82,389), and Unemployed (82,272).
- **Default Rate (%) by Employment Type:** Highlights default exposure from Unemployed (3.39%) down to Full-time (2.36%).
- **AVG Loan Amount by Age Groups:** Shows borrowing averages across Adults (127,901), Middle Age Adults (127,459), Senior Citizens (127,355), and Teen (126,674).
- **Default Rate (%) by Year:** Annual trajectory from 2013 (11.62%) to 2018 (11.60%), peaking at 11.75% in 2016.

### 2. Applicant Demographics and Financial Profile
- **Median Loan Amount by Credit Score Category:** Low (128,397), Medium (127,764), Very Low (127,515), and High (127,149).
- **AVG Loan Amt (High Credit) by Age Groups and Marital Status:** Donut breakdown centered at 127.52K across age and marital segments.
- **Total Loan (Adults) by Credit Score Bins:** Medium (4.6bn), High (4.5bn), Very Low (2.3bn), and Low (1.1bn).
- **Loan (Middle Age Adults) by Have Mortgage / Dependent:** Side-by-side comparison across Yes and No states (~3.1bn each).
- **Number of Loans by Education Type:** Bachelor's (64,366), High School (63,903), Master's (63,541), and PhD (63,537).

### 3. Financial Risk Metrics
- **YOY Loan Amount Change by Year:** Annual percentage/rate shifts from 2013 (0.00000) through 2018 (1.72877).
- **YOY Default Loan Change by Year:** Annual movement from 2013 (0.0) to 2018 (1.9), with a peak of 2.7 in 2015 and trough of -2.8 in 2017.
- **YTD Loan Amount By Marital Status:** Flow comparison across Divorced, Married, and Single segments.
- **Loan Amount Decomposition Tree:** Hierarchical breakdown by Income Bracket (filtered to High Income in the snapshot) and Employment Type.

## Tools & Stack
- Microsoft Power BI Desktop (DAX measures, TMDL/model view, multi-page report layout)

## Repository Structure
- `*.pbix` — Power BI report file
- `screenshots/` — Dashboard preview images (`P1.png`, `P2.png`, `P3.png`)
- `README.md` — Project documentation
```[cite: 1, 2, 3]
