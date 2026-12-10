# Loan and Credit Risk Analysis | Power BI Dashboard

An interactive Power BI dashboard analysing loan defaults, identifying where lending risk is concentrated, and providing insights to support better lending decisions.

![Default Overview](images/01%20Default%20Overview.png)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Tools Used](#tools-used)
5. [Data Preparation](#data-preparation)
6. [Dashboard Structure](#dashboard-structure)
7. [Key Metrics](#key-metrics)
8. [Business Questions and Key Insights](#business-questions-and-key-insights)
9. [Overall Recommendations](#overall-recommendations)
10. [Limitations](#limitations)
11. [How to Open the Project](#how-to-open-the-project)
12. [Repository Structure](#repository-structure)
13. [About the Analyst](#about-the-analyst)

---

## Project Overview

Lenders face financial risk when borrowers fail to repay their loans. This project analyses 32,416 loan records to understand default patterns and identify borrower and loan characteristics associated with higher credit risk.

The findings are presented in a three-page interactive Power BI dashboard, supported by insights and recommendations addressing five business questions.

## Business Problem

Lenders need to understand which loans and borrower groups carry higher credit risk. Without adequate assessment, they may approve loans that borrowers struggle to repay.

This analysis addresses five questions:

1. What is the overall default rate, and how much money is at risk?
2. Which loan purposes have the highest default rates?
3. How do loan grade and interest rate relate to default?
4. Which borrower profiles have the highest default rates?
5. How do loan size and the loan-to-income ratio relate to default?

## Dataset

- **Source:** Kaggle – Credit Risk Dataset
- **Dataset URL:** https://www.kaggle.com/datasets/laotse/credit-risk-dataset
- **Dataset creator:** Lao Tse
- **Licence:** CC0 1.0 Universal (Public Domain Dedication)
- **Final records after cleaning:** 32,416
- **Columns:** 12
- **Format:** CSV
- **Target variable:** `loan_status` (0 = non-default, 1 = default)

The dataset contains the following fields:

| Field | Description |
|---|---|
| `person_age` | Borrower's age |
| `person_income` | Borrower's annual income |
| `person_home_ownership` | Rent, Own, Mortgage or Other |
| `person_emp_length` | Employment length in years |
| `loan_intent` | Purpose of the loan |
| `loan_grade` | Credit grade from A (lowest risk) to G (highest risk) |
| `loan_amnt` | Loan amount |
| `loan_int_rate` | Loan interest rate (%) |
| `loan_status` | Default status |
| `loan_percent_income` | Loan amount as a share of annual income |
| `cb_person_default_on_file` | Previous default history |
| `cb_person_cred_hist_length` | Length of credit history |

> **Currency note:** The dataset does not specify a currency, so monetary values are shown without a currency symbol.

## Tools Used

- **Power Query:** Data cleaning, missing-value treatment and creation of band columns.
- **Power BI Desktop:** Data modelling, DAX calculations and dashboard development.
- **DAX:** Creation of calculated measures, including Default Rate and Money at Risk.

## Data Preparation

Data preparation was carried out in Power Query before the dashboard was developed.

1. Reviewed the dataset structure and column data types.
2. Checked for duplicate records and removed 165 duplicates, leaving 32,416 records.
3. Identified 895 missing values in `person_emp_length` and 3,116 missing values in `loan_int_rate`.
4. Replaced missing values in these two columns with their respective column medians. Median imputation helps limit the influence of unusually high or low values.
5. Checked the columns for errors and applied the changes using Close & Apply.
6. Created four band columns to group numerical values into categories:
   - **Income Band:** Below 25K, 25K–49K, 50K–74K, 75K–99K, 100K and above.
   - **Employment Band:** Below 2 years, 2–4 years, 5–9 years, 10–14 years, 15 years and above.
   - **Loan Amount Band:** Below 5K, 5K–9.9K, 10K–14.9K, 15K–19.9K, 20K and above.
   - **Loan Percent Income Band:** Below 10%, 10%–19%, 20%–29%, 30%–39%, 40% and above.
7. Created DAX measures for:
   - **Default Rate:** Number of defaulted loans divided by total loans.
   - **Money at Risk:** Loan value associated with defaulted loans.

## Dashboard Structure

The Power BI report contains three interactive pages.

### 1. Default Overview

Shows the headline KPIs (Default Rate and Money at Risk), the split between default and non-default loans, and default rates by loan purpose, loan grade and home ownership. It also presents loan counts and average interest rates by loan grade.

![Default Overview](images/01%20Default%20Overview.png)

![Default Overview – continued](images/02%20Default%20Overview.png)

### 2. Borrower Risk Analysis

Shows default rates across income bands, employment length, loan amount bands and loan-to-income bands.

![Borrower Risk Analysis](images/03%20Borrower%20Risk%20Analysis.png)

### 3. Insights and Recommendations

Presents the findings and recommendations developed from the five business questions.

![Insights and Recommendations 1](images/04%20Insights%20%26%20Recommendations01.png)

![Insights and Recommendations 2](images/05%20Insights%20%26%20Recommendations%2002.png)

![Insights and Recommendations 3](images/06%20Insights%20%26%20Recommendations%2003.png)

![Insights and Recommendations 4](images/07%20Insights%20%26%20Recommendations%2004.png)

![Insights and Recommendations 5](images/08%20Insights%20%26%20Recommendations%2005.png)

**Interactivity:** Slicers for Home Ownership, Loan Grade, Income Band and Loan Amount Band allow users to filter visuals and compare borrower groups.

## Key Metrics

| Metric | Result |
|---|---|
| Overall default rate | 22% (about 1 in every 5 loans) |
| Money at Risk | 77M |
| Non-default loans | About 25K |
| Defaulted loans | About 7K |

Money at Risk represents the loan value associated with defaulted loans. It is not a measure of confirmed financial losses.

---

## Business Questions and Key Insights

### Q1. What is the overall default rate and money at risk?

- About 22% of loans defaulted, approximately one in five loans.
- About 77M in loan value is associated with defaulted loans.
- A significant share of the loan portfolio is exposed to credit risk.

### Q2. Which loan purposes have the highest default rates?

| Loan Purpose | Default Rate |
|---|---|
| Debt consolidation | 29% |
| Medical | 27% |
| Home improvement | 26% |
| Personal | 20% |
| Education | 17% |
| Venture | 15% |

Debt consolidation, medical and home improvement loans recorded the highest default rates. Venture loans recorded the lowest.

### Q3. How do loan grade and interest rate relate to default?

| Loan Grade | Number of Loans | Default Rate | Average Interest Rate |
|---|---|---|---|
| A | 10,777 | 10% | 7% |
| B | 10,451 | 16% | 11% |
| C | 6,458 | 21% | 13% |
| D | 3,626 | 59% | 15% |
| E | 964 | 64% | 17% |
| F | 241 | 71% | 19% |
| G | 64 | 98% | 20% |

- Lower loan grades are associated with both higher interest rates and higher default rates.
- Default rates increase sharply from 21% in Grade C to 59% in Grade D.
- Grade G recorded the highest default rate at 98%. However, this group contains only 64 loans, so the result should be interpreted with caution.

### Q4. Which borrower profiles have the highest default rates?

**Home Ownership**

| Home Ownership | Default Rate |
|---|---|
| Rent | 32% |
| Other | 31% |
| Mortgage | 13% |
| Own | 7% |

**Income Band**

| Income Band | Default Rate |
|---|---|
| Below 25K | 54% |
| 25K–49K | 29% |
| 50K–74K | 18% |
| 75K–99K | 11% |
| 100K and above | 9% |

**Employment Length**

| Employment Length | Default Rate |
|---|---|
| Below 2 years | 28% |
| 2–4 years | 23% |
| 5–9 years | 18% |
| 10–14 years | 16% |
| 15 years and above | 17% |

**Key findings:**

- Renters and borrowers in the Other home ownership category recorded the highest default rates, while owners recorded the lowest. The Other group is relatively small, so its result should be interpreted cautiously.
- Borrowers earning below 25K recorded the highest default rate at 54%. Default rates were lower across the higher income bands.
- Borrowers with less than two years of employment recorded the highest employment-band default rate at 28%. Rates were lower among borrowers with longer employment histories.

### Q5. How do loan size and the loan-to-income ratio relate to default?

**Loan Amount Band**

| Loan Amount Band | Default Rate |
|---|---|
| Below 5K | 21% |
| 5K–9.9K | 18% |
| 10K–14.9K | 21% |
| 15K–19.9K | 28% |
| 20K and above | 34% |

**Loan Percent Income Band**

| Loan Percent Income Band | Default Rate |
|---|---|
| Below 10% | 12% |
| 10%–19% | 15% |
| 20%–29% | 21% |
| 30%–39% | 62% |
| 40% and above | 74% |

**Key findings:**

- Loans of 20K and above recorded the highest loan-amount-band default rate at 34%.
- Borrowers whose loan amount represented 40% or more of their income recorded the highest default rate at 74%.
- Default rates were lowest for loans of 5K–9.9K and for borrowers whose loan amount represented less than 10% of their income.
- Default rates increased sharply from 21% to 62% when the loan-to-income proportion reached the 30%–39% band.

---

## Overall Recommendations

1. **Strengthen affordability checks.** Assess loan amounts against borrower income before approval and set responsible lending limits. The analysis shows a sharp increase in default rates in the 30%–39% loan-to-income band.
2. **Review lower credit grades carefully.** Apply closer assessment and monitoring to Grades D to G, and ensure lending decisions reflect the observed credit risk.
3. **Verify income and employment stability.** Require appropriate proof of income and assess employment stability when evaluating repayment capacity.
4. **Pay attention to higher-risk loan purposes.** Assess income, existing debts and repayment capacity before approving debt consolidation, medical and home improvement loans.
5. **Monitor repayment performance.** Confirm that borrowers can afford repayments before approval and follow up early when repayments are missed.
6. **Consider several risk indicators together.** Combine home ownership, income, employment history, credit grade and loan affordability rather than relying on one factor.

These recommendations are based on observed patterns in the dataset and should be considered alongside other credit assessment factors.

## Limitations

- The analysis identifies relationships between borrower and loan characteristics and default rates. It does not establish causation.
- Missing values in employment length and interest rate were replaced with medians.
- Some groups, including loan grade G (64 loans) and home ownership Other, contain relatively few records and should be interpreted cautiously.
- The dataset has no dates, so changes in default rates over time cannot be analysed.
- Money at Risk represents the value of loans associated with defaults, not confirmed realised losses.
- The analysis is descriptive and does not constitute a predictive credit scoring model.

## How to Open the Project

1. Download the Power BI file (`.pbix`) from this repository.
2. Open it using Microsoft Power BI Desktop (free to download).
3. Navigate through the three dashboard pages.
4. Use the slicers to explore different borrower and loan groups.

## Repository Structure

```
credit-risk-analysis/
├── README.md
├── Loan and Credit Risk Analysis.pbix
├── data/
│   └── credit risk dataset.csv
└── images/
    ├── 01 Default Overview.png
    ├── 02 Default Overview.png
    ├── 03 Borrower Risk Analysis.png
    ├── 04 Insights & Recommendations01.png
    ├── 05 Insights & Recommendations 02.png
    ├── 06 Insights & Recommendations 03.png
    ├── 07 Insights & Recommendations 04.png
    └── 08 Insights & Recommendations 05.png
```

## About the Analyst

I hold a Bachelor of Business Management in Finance & Banking (Second Class Upper Division) from Moi University.

My professional experience includes:

- Finance Assistant, Dectors Triple G Security Ltd (December 2024 to present)
- Direct Sales Representative, SBM Bank Kenya (August 2023 to October 2024)
- Customer Service Representative, Bridging Gaps Microfinance

My background in finance and banking has shaped my interest in using data to understand business performance, assess financial risk and support better decisions. I am developing my skills in Excel, Power BI, Python and SQL as I work towards becoming a Business Analyst.

**Connect with me:** [LinkedIn](https://www.linkedin.com/in/lonah-kishia)

**Other portfolio project:** [Supermarket Sales Analysis (Excel)](https://github.com/lonahkisanga-stack/supermarket-sales-analysis)
