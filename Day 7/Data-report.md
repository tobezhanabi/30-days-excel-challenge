# Department Expense Analysis

**Excel Day 7 Challenge: Expense Report Project**

Prepared by Tobenna Okeke | December 2026 | Framework: PACE (Plan, Analyse, Construct, Execute) | Source: Day07\_Practice\_Challenge.xlsx (500 transactions, 7 departments, 7 categories, 12 months)

## Executive Summary

Across all 500 expense lines, the business planned to spend **$2,756,656** and actually spent **$3,181,620**, an overspend of **$424,964 (15.4%)**. Every department finished over budget.

- **Operations (+26.9%) and Logistics (+24.2%)** have the largest overruns by percentage, and together account for 43% of the total overspend.
- **Travel** is the biggest problem category: $119,744 over (+27.2%). It is the only category above 25%, while Equipment is the only one that came in under budget.
- **January ($356,526) and July ($328,856)** are the highest-spend months. **December** has the worst budget discipline, with actual spend 42% above plan.
- **277 of 500 lines (55%)** were over budget, and **232 lines (46%)** exceeded their budget by more than 20%.

## 1. Plan

**Objective:** build a clear expense report that shows total spend, budget status by department, and the places where overspend is concentrated.

**Questions answered:**

1. Which departments and categories are going over budget, and by how much?
2. In which months is spending highest?
3. How many individual transactions break the 20% overspend threshold?

## 2. Analyse

### Dataset

Each row is one expense line with a Department, Category, Month, Planned Budget, Actual Spend, an optional Note, and a calculated Budget Status. Only the Notes column has gaps (97 blank cells), so no cleaning of the numeric fields was needed.

**Budget Status rule:** On Budget when Actual Spend is less than or equal to Planned Budget, otherwise Over Budget.

### Spend by Department

| Department | Planned Budget (USD) | Actual Spend (USD) | Variance (USD) | Variance (%) |
| --- | --- | --- | --- | --- |
| Operations | 357,993 | 454,227 | +96,234 | +26.9% |
| Logistics | 353,332 | 438,863 | +85,531 | +24.2% |
| Marketing | 374,352 | 429,653 | +55,301 | +14.8% |
| IT | 427,757 | 485,443 | +57,686 | +13.5% |
| HR | 439,309 | 493,937 | +54,628 | +12.4% |
| Sales | 371,246 | 411,288 | +40,042 | +10.8% |
| Finance | 432,667 | 468,209 | +35,542 | +8.2% |
| **Total** | **2,756,656** | **3,181,620** | **+424,964** | **+15.4%** |

HR and IT spend the most in dollars, but Operations and Logistics are the least disciplined relative to their budgets. Finance is the most controlled.

### Spend by Category

| Category | Planned Budget (USD) | Actual Spend (USD) | Variance (USD) | Variance (%) |
| --- | --- | --- | --- | --- |
| Travel | 439,776 | 559,520 | +119,744 | +27.2% |
| Supplies | 398,301 | 477,309 | +79,008 | +19.8% |
| Events | 349,008 | 409,643 | +60,635 | +17.4% |
| Training | 380,010 | 441,205 | +61,195 | +16.1% |
| Software | 401,295 | 457,604 | +56,309 | +14.0% |
| Consulting | 377,084 | 428,841 | +51,757 | +13.7% |
| Equipment | 411,182 | 407,498 | -3,684 | -0.9% |

Travel alone is 28% of the total overspend. IT ($116,407) and Operations ($109,647) are the heaviest Travel spenders, with Marketing close behind ($97,820).

### Spend by Month

| Month | Actual Spend (USD) | Variance (%) |
| --- | --- | --- |
| January | 356,526 | +20.1% |
| July | 328,856 | +22.3% |
| October | 288,249 | +8.3% |
| September | 286,062 | +14.7% |
| May | 273,584 | +28.0% |
| December | 271,892 | +42.0% |
| February | 258,159 | +9.8% |
| June | 247,730 | +9.1% |
| April | 243,797 | +16.9% |
| August | 225,942 | +25.3% |
| November | 220,662 | -0.2% |
| March | 180,161 | -9.1% |

March is the lowest-spend month and the only month clearly under budget. November finished almost exactly on plan.

### Budget Notes

Lines flagged **Refund expected** have the largest net overspend ($143,415 across 92 lines) and the highest share over budget (61%). Part of this may be recoverable, so it is worth following up before treating it as lost spend.

### Extreme Lines

The largest single overrun is Marketing Supplies in March: a $1,258 budget against $11,395 actual (+$10,137). Many lines have very small budgets, so line-level percentages swing widely (median line: +12.6%). The department, category and month totals above are more reliable for decisions than any single row.

## 3. Construct

The workbook was built in Excel using these steps:

1. **Budget Status column** using an IF formula (Over Budget when Actual Spend is greater than Planned Budget), colour-coded with conditional formatting.
2. **PivotTable and clustered column PivotChart** of Planned Budget vs Actual Spend by Department, with a Budget Status filter.
3. **Conditional formatting** with a custom formula that highlights every row overspending by more than 20% of its planned budget.
4. **Category doughnut and column charts** to show how spend is distributed across categories.
5. **Monthly PivotTable, sorted largest to smallest, with a treemap** to show which months carry the most spend.

## 4. Execute: Recommendations

1. **Review Operations and Logistics first.** Both are about 25% over plan and drive 43% of the overspend. Ask whether budgets were set too low or spend is unmanaged.
2. **Put controls on Travel.** Introduce pre-approval or a per-trip cap, since it is the largest overrun.
3. **Plan for peak months.** January and July are the highest-spend months, and December and May are far over plan. Build seasonality into budgets instead of using flat monthly amounts.
4. **Chase expected refunds.** Confirm which Refund expected lines have been recovered and update actuals.
5. **Use the 20% rule as a monthly alert.** The conditional formatting flags 232 lines, so review them regularly, starting with the largest dollar variances.
6. **Copy Equipment and Finance practices.** Both stayed close to or under budget.

## Data Notes

- Variance % is calculated on totals (total variance divided by total planned budget), not as an average of row percentages.
- All figures are in US dollars and come directly from the 500 rows in the Expense\_Data sheet.
