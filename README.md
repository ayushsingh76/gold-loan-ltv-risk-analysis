# Gold Loan LTV Breach Early Warning

**Banking & Finance** · SQL, Python (pandas, seaborn)

Gold prices have fallen sharply. Find which active gold loans now breach the regulatory LTV cap, how much money is at risk, and where.

> A live industry project on [JobPrax](https://www.jobprax.com). The client, Suvarna Finance Ltd, and its data are simulated.
> Certificate: [https://www.jobprax.com/certificates/DD-4TRD-XXAF](https://www.jobprax.com/certificates/DD-4TRD-XXAF)

## Business problem

Management does not know how many active gold loans currently breach the 75% LTV cap, how much outstanding principal is exposed, or which schemes, states and branches are driving the problem. The risk team needs a reliable, reproducible assessment as of 15 October 2026 to plan margin calls before the next risk committee.

## Objectives

- Measure the fall in the gold rate from its 2026 peak to the assessment date.
- Recalculate the current LTV of every active gold loan using the latest gold rate.
- Quantify the number of loans and the outstanding principal above the 75% cap, and above 80% (critical).
- Identify the schemes, disbursal periods, states and branches that contribute most to breaches.
- Recommend a prioritised margin-call plan and any change needed to lending policy.

## Executive summary

This analysis evaluates the gold loan portfolio of Suvarna Finance as of 15 October 2026. The objective is to identify active loans exceeding the 75% Loan-to-Value (LTV) limit and measure the financial risk caused by the decline in gold prices.

After removing duplicate records and excluding loans that could not be assessed, the analysis identified [FILL] assessable active loans. Out of these, [FILL] loans breached the 75% LTV limit, including [FILL] critical loans above 80%.

The analysis also examined risk by scheme, region, state, branch, occupation and disbursal month. These findings can help the company prioritise customer repayments, monitor high-risk branches and strengthen its lending policies.

## Key findings

The analysis produced the following key findings:

1. A total of [FILL] assessable active loans were identified as exceeding the 75% LTV threshold.
2. [FILL] loans were classified as critical breaches because their LTV exceeded 80%.
3. The total outstanding principal in breach was ₹[FILL].
4. The [FILL] scheme showed the highest breach exposure.
5. The analysis identified high-risk regions and branches based on their breach rates.
6. Monthly analysis highlighted the disbursal periods contributing to breached outstanding.
7. A further 5% decline in gold prices could increase the number of loans exceeding the 75% LTV limit.

Overall, the findings show the importance of monitoring collateral values and outstanding loan balances regularly.

## Recommendations

1. Prioritise critical breach loans above 80% LTV for immediate customer follow-up and margin calls.
2. Contact customers with LTV above 75% and request partial principal repayment or additional gold collateral.
3. Closely monitor high-risk branches and regions through regular risk reports.
4. Review the Express loan scheme's lending policy and initial LTV limits.
5. Introduce automated alerts when a loan approaches the 75% LTV threshold.
6. Recalculate LTV regularly using the latest available gold prices to identify potential risks early.

## What I did

- Solved 50 of 50 analysis tasks tied to the business requirements
- Explored and charted the data in Python, in [`notebook/analysis.ipynb`](notebook/analysis.ipynb)
- Wrote a final report with findings and recommendations, in [`report/report.md`](report/report.md)

## Skills

Data cleaning · Joins and aggregation · Business rules · Risk metrics · Executive reporting

## Data

- **Gold loans** (`gold_loans.csv`): One row per loan as extracted from the loan system. Contains duplicates and inconsistent formats.
- **Repayments** (`repayments.csv`): Every payment received. Interest payments do not reduce the principal.
- **Gold rates** (`gold_rates.csv`): Daily 24K gold rate used for valuation (no rates on Sundays and some holidays).
- **Branches** (`branches.csv`): Branch master data.
- **Customers** (`customers.csv`): Customer profile (no personal identifiers).

Column details and a sample of each table are in [`data/`](data).

## Repository structure

```
notebook/     Python analysis
report/       final report and charts
data/         table samples and column descriptions
```
