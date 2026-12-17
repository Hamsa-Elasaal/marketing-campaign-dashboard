# Marketing Campaign Performance

An Excel analysis and interactive web report comparing campaign performance across four marketing channels using a 2,000-record training dataset. It compares spend, return on ad spend, and conversion metrics across campaigns, audience segments, and campaign start months.

## Dashboard question

Which channels, campaign types, and audience segments had the highest return on ad spend, and how did it vary by campaign start month?

## Preview

![Campaign Analysis worksheet from the Excel workbook, including the campaign metrics table and campaign ROAS chart](images/excel-campaign-analysis.png)

*Campaign Analysis worksheet from the Excel workbook.*

## Interactive report

[Open the interactive report](https://hamsa-elasaal.github.io/marketing-campaign-dashboard/)

## Data source

The analysis uses training data from the `Data` sheet of the Excel project workbook. The workbook does not name an original source or reuse license. This repo includes a [data dictionary](data/README.md) and aggregate results, but not the workbook or raw data. The workbook uses `$` without specifying a currency code.

## Tools

- Microsoft Excel: tables, formulas, pivot tables, and charts.
- HTML, CSS, JavaScript, and Chart.js: interactive report with chart tooltips and expandable tables.

## Key results

- **Overall:** 8.16M in spend and 21.22M in revenue, for **2.60× ROAS** (total revenue divided by total spend).
- **Channels:** Paid Ads had the highest ROAS (**2.62×**) and Influencer Marketing the lowest (**2.56×**); the unrounded gap was 0.053×.
- **Campaign types:** Shop & Share (**2.71×**) and Wishlist Wonders (**2.70×**) led on ROAS. Shop & Share also had the highest conversion rate among the six campaign types (**53.92%**).
- **Locations:** Bacău had the highest ROAS (**2.67×**) and Târgu Mureș the lowest (**2.55×**) among the five locations in the workbook.
- **Start-month trend:** January 2023 had the highest ROAS (**2.72×**). March 2023 had **2.47×**, but includes only 36 campaigns that started through March 5, so it is not directly comparable with full months.

## Repository layout

1. [`data/`](data/): data dictionary and provenance note.
2. [`docs/`](docs/): interactive HTML report and GitHub Pages source.
3. [`images/`](images/): render of the Campaign Analysis worksheet.
4. `README.md`: project overview.
