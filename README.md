# Invoice Portfolio KPI Dashboard

An interactive Power BI dashboard built on the same real 50,000-row invoice/accounts receivable dataset used throughout this portfolio (see [Risk Management Formulas](https://github.com/CalynJ/Risk-Management-Formulas) and the [dbt project](https://github.com/CalynJ/dbt-invoice)), completing the pipeline from raw data through SQL and dbt modeling into a finished, interactive visual layer.

## What it does

- **Executive Summary page**: four KPI cards (Total AR, Open AR, ADTP, Past Due Count), an aging bucket breakdown, and a top-10 customer concentration risk chart
- **Customer Drilldown page**: invoice-level detail table with a working **drillthrough** — clicking any customer bar on the Executive Summary page jumps here filtered to just that customer's invoices
- **Slicers page**: aging bucket and open/closed filters, synced across all three pages

## Files

- `KPI_Dashboard.pbix` — the full Power BI file, open in Power BI Desktop to explore live
- `screenshots/` — static views of each page for anyone browsing without Power BI installed

## A data quality finding, visualized

This dashboard surfaces the same entity-resolution issue documented in the SQL and dbt repos, but here it's directly visible: when the concentration chart was first built grouping by customer *name*, the entire top 10 was a single real customer (a major retail chain) fragmented across name spelling variants ("WAL-MAR corp," "WAL-MAR llc," "WAL-MAR foundation," etc.), each showing as a separate, misleadingly small bar.

Rebuilding the chart grouped by customer *ID* instead of name collapsed these into one accurate bar, revealing the true concentration risk: this single customer represents roughly 17% of total portfolio exposure — several times larger than the next closest account. This is a concrete example of why entity resolution matters in risk reporting: the wrong grouping doesn't just look messy, it actively hides real concentration risk from decision-makers.

## Key DAX measures

- `Total AR`, `Open AR` — portfolio exposure totals
- `ADTP` — Average Days to Pay, calculated from invoice/clearing date deltas (this metric has no direct API endpoint in most factoring platforms and has to be derived from raw date fields)
- `Aging Bucket` — per-invoice risk tier classification (0-30/31-45/46-60/61-90/90+ days, plus open/past-due status)
- `Concentration %` — each customer's share of total portfolio AR, calculated with `DIVIDE()` and `ALL()` to correctly ignore row-level filter context

## Data notes

Same source data and caveats as the SQL and dbt repos: this dataset covers Dec 2018–May 2020, so aging calculations use the dataset's own most recent date as the reference point rather than today's date.
