# Customer Survey Bias and Weighted Analysis

## Project Overview
This project analyses geographical representation bias in customer survey responses and applies statistical weighting to improve population-level estimates.

## Project Objectives
- Clean and validate customer survey responses.
- Identify overrepresented and underrepresented geographical blocks.
- Compare survey distribution with actual customer distribution.
- Calculate block-wise statistical weights.
- Compare weighted and unweighted survey results.
- Develop a visual dashboard for business insights.

## Tools Used
- Google Sheets
- Microsoft Excel
- GitHub

## Dataset Overview

| Metric | Value |
|---|---:|
| Completed interviews | 1,126 |
| Total customer accounts | 18,640 |
| Geographical blocks | 5 |
| Valid UPI responses | 805 |
| Missing or excluded UPI responses | 321 |

## Methodology

1. Data cleaning and filtering
2. Standardization of geographical block names
3. Survey share calculation
4. Actual customer share calculation
5. Representation bias identification
6. Statistical weight calculation
7. Weighted and unweighted analysis
8. Dashboard development

**Statistical Weight = Actual Customer Share / Survey Share**

## Key Results

| Metric | Result |
|---|---:|
| Unweighted UPI usage | 61.49% |
| Weighted UPI usage | 59.93% |
| Percentage point difference | -1.56 pp |
| Relative percentage change | -2.54% |

## Key Findings
- Bijakhar and Kosamdih were overrepresented.
- Harrabahar, Khairwani and Tendupani were underrepresented.
- Khairwani received the highest statistical weight.
- Applying geographical weights reduced the estimated UPI usage rate.

## Dashboard
The dashboard includes four KPI cards, a geographical representation comparison chart, a statistical weights chart and a weighted versus unweighted UPI usage chart.

### Dashboard Overview

![Dashboard Overview](dashboard_part1.png)

### Statistical Weighting and Key Findings

![Weighted Analysis](dashboard_part2.png)

## Limitations
Geographical weighting helps address unequal block representation but does not necessarily eliminate nonresponse bias. Missing UPI responses may still affect the final estimate.

## Skills Demonstrated
- Data Cleaning
- Exploratory Data Analysis
- Statistical Weighting
- Survey Bias Analysis
- Spreadsheet Formulas
- Data Visualization
- Dashboard Development
- Business Insights

## Conclusion
This project demonstrates how statistical weighting can improve geographical representation and support more informed business decisions.

## Author
Shashank Kumar

BCA – Data Science

Aspiring Data Scientist
