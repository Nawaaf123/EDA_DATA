# Mall Customers — Cleaning, EDA & Feature Engineering

Exploratory analysis of 200 mall customers (age, gender, annual income, spending score).

## Contents
- `mall_customers_eda.ipynb` — full analysis
- `Mall_Customers.csv` — source data

## Approach
**Cleaning** — checked for missing values, duplicate rows, duplicate IDs, and outliers (IQR method). The data proved exceptionally clean: zero missing, zero duplicates, no invalid entries.

**EDA** — six visualisations: histograms, boxplots by gender, correlation heatmap, scatter plots, and a count plot.

**Feature engineering** — age bands, income brackets, a spend-to-income ratio, and a customer segment label encoding the cluster structure found during EDA.

## Key finding
Income and spending score have a correlation of **~0.01** — apparently no relationship at all.

The scatter plot shows this is false. There are **five distinct customer clusters**. High earners split into two opposite camps — big spenders and misers — and the two groups pull the trend line in opposite directions, cancelling out and forcing the correlation to zero.

The relationship is strong. It just isn't *linear*, and a correlation coefficient can only see straight lines.

**Always plot before trusting a summary statistic.**

## Other insights
- Age is the only real predictor of spending (r = −0.33), and it acts as a **ceiling**, not a slope — almost nobody over 45 is a high spender.
- Gender does not meaningfully separate customers on any metric (51.5 vs 48.5 mean spending score) — gender-based targeting would be wasted spend.
- The customer base skews young: mean age 38.9 but median 36. The mean overstates the typical customer.
- Two customers at $137k income are flagged as outliers by the IQR rule, but are plausible high earners rather than errors. **Retained, not dropped** — income is the central variable, and deleting them would remove real signal.

## Stack
Python · pandas · numpy · matplotlib · seaborn
