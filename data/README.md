# Data dictionary

The project uses the `Data` sheet in `Marketing_Campaign_Dashboard_Hamsa hani.xlsx`, which has 2,000 training records with unique campaign IDs. The workbook does not name an original publisher, link to a source, or identify a reuse license. The workbook and raw rows are not included. The HTML report contains aggregate figures only.

| Workbook field(s) | Meaning |
| --- | --- |
| `Campaign_ID`, `Campaign_Name` | Unique record ID and campaign name used to group campaigns. |
| `Marketing_Channel` | Email, Influencer Marketing, Paid Ads or Social Media. |
| `Start_Date`, `End_Date`, `Start_Month` | Start and end dates as stored; `Start_Month` is the start date formatted as `YYYY-MM`. Trend charts group by `Start_Month`. |
| `Impressions`, `Clicks`, `Conversions` | Recorded activity counts. The underlying workbook values include fractions, even when Excel displays them rounded. |
| `Total_Spend`, `Revenue_Generated` | Spend and revenue. Excel displays `$` but gives no currency code. |
| `Location`, `Age_Group`, `Gender` | Segment labels as supplied in the workbook. |
| `CTR`, `Conversion_Rate` | Clicks ÷ impressions and conversions ÷ clicks, respectively. |
| `CPC`, `CPA` | Spend ÷ clicks and spend ÷ conversions, respectively. |
| `ROAS` | Revenue ÷ spend (return on ad spend). |

For overall and group-level metrics, divide the corresponding sums rather than averaging individual row ratios. Campaign start dates run from May 11, 2022 to March 5, 2023; the March 2023 group contains only 36 records.
