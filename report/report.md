# Gold Loan LTV Breach Early Warning: final report

## Executive summary

This analysis evaluates the gold loan portfolio of Suvarna Finance as of 15 October 2026. The objective is to identify active loans exceeding the 75% Loan-to-Value (LTV) limit and measure the financial risk caused by the decline in gold prices.

After removing duplicate records and excluding loans that could not be assessed, the analysis identified [FILL] assessable active loans. Out of these, [FILL] loans breached the 75% LTV limit, including [FILL] critical loans above 80%.

The analysis also examined risk by scheme, region, state, branch, occupation and disbursal month. These findings can help the company prioritise customer repayments, monitor high-risk branches and strengthen its lending policies.

## Data quality

The original gold loan dataset contained 24,280 records, including 280 exact duplicate records. After removing duplicates, 24,000 unique records remained.

The following data quality issues were handled:

1. Duplicates: Exact duplicate loan records were removed to prevent double counting.
2. Inconsistent status formats: Loan status values were standardised to ensure consistent identification of active loans.
3. Inconsistent gold purity formats: Different formats such as 22K, 22 KT and 916 were mapped to standard karat values.
4. Missing and invalid values: Active loans with missing gold weight, missing tenure, invalid principal values or other unusable information were excluded from the assessable portfolio where applicable.
5. Data integration: Loan, repayment, gold rate, branch and customer datasets were combined using their relevant identifiers.

These steps improved data consistency and helped produce more reliable LTV and breach calculations.

## Findings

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
