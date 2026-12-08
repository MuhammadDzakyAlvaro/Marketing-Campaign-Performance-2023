# Marketing Campaign Performance 2023

**>Independent Project**

>The dataset I used is a synthetic dataset that I came across while learning data cleaning through YouTube. Initially, I chose to work with it out of curiosity and decided to turn it into a personal project. After performing data cleaning using Python, I used AI to help develop a business case tailored to the available data. I then proceeded to create visualizations using Tableau and interpret the results to address the business questions outlined in the business case.

Evaluation of 2023 marketing performance across five channels (Email, Facebook, Google Ads, Instagram, TikTok) to support 2024 budget planning.

**Tools:** Python (pandas, numpy, matplotlib, seaborn) · Tableau Public

**Dataset:** [marketing_campaign_data (Google Drive)](https://drive.google.com/file/d/1MGq59C5Y-6VZMHvHBczoJUlvLi7Mpiy1/view?usp=drive_link)

**Interactive dashboard:** [Tableau Public](https://public.tableau.com/app/profile/jaki.al/viz/visualization_progress/Dashboard1)

---

## Business Problem

The Marketing Director asked the Data Analytics team for a single, clear view of whether the 2023 marketing budget actually paid off. The company ran campaigns on five channels all year and spent a sizable amount, but had no consolidated picture of the results. The answers had to be usable for decisions and readable by a non-technical team.

**Questions to answer:**

1. **Overall picture:** How many people did we reach, how many showed interest, and how many converted? Did results improve quarter over quarter?
2. **Channel comparison:** Which channel deserves more budget and which needs review, based on conversions, traffic quality, and cost?
3. **Best and weakest quarter:** Which quarter performed best, which struggled, and why?
4. **Channels to watch:** Did any channel rise or fall sharply mid-year? Which ones are stable and which are risky?
5. **Recommendations:** What are the three most important actions for 2024?

**Scope**

| Item | Detail |
|---|---|
| Period | January to December 2023 (Q1 to Q4) |
| Channels | Email, Facebook, Google Ads, Instagram, TikTok |
| Metrics | Impressions, clicks, conversions, spend, number of campaigns |
| Out of scope | Revenue and profit per conversion (not yet available) |

**Success criteria:** the marketing team can say which channels to increase, keep, or cut (with reasons), understand why certain quarters went up or down, and bring the analysis to the 2024 budget meeting without extra technical explanation.

---

## About the Data

The raw dataset (`marketing_campaign_data_messy.csv`) has **2,020 rows and 12 columns**, one row per campaign:

| Column | Description |
|---|---|
| `campaign_id` | Unique campaign ID (e.g. `CMP-00001`) |
| `campaign_name` | Campaign name |
| `start_date`, `end_date` | Campaign start and end dates |
| `channel` | Email, Facebook, Google Ads, Instagram, TikTok |
| `impressions` | Times the ad was shown |
| `clicks` | Clicks on the ad |
| `spend` | Campaign cost (USD) |
| `conversions` | Number of conversions |
| `active` | Whether the campaign is active |
| `campaign_tag` | Short channel code (EM, FA, GO, IN, TI) |

The data was intentionally messy. Cleaning was done in [`Clean_Marketing_Campaign.ipynb`](CleaningAndVisualization/Clean_Marketing_Campaign.ipynb):

| # | Issue found | Fix |
|---|---|---|
| 1 | Column names with extra spaces and mixed casing | Stripped, lowercased, spaces replaced with `_` |
| 2 | `spend` stored as text with `$` symbols | Removed non-numeric characters, converted to numeric |
| 3 | Channel typos (`Gogle`, `Insta_gram`, `Facebok`, `Tik_Tok`, `E-mail`) | Mapped to the correct channel names |
| 4 | `active` had mixed values (`Y`, `Yes`, `1`, `True`, `0`, `No`, `False`) | Mapped to a proper boolean |
| 5 | Dates stored as text in inconsistent formats | Converted to `datetime`; invalid dates became `NaT` |
| 6 | Duplicate `clicks` column | Dropped the second one |
| 7 | Logic check: clicks > impressions | None found |
| 8 | Logic check: `start_date` after `end_date` | Swapped the two dates |
| 9 | `spend` outliers: one value of $500,000 and negative values | Dropped rows above $6,100; converted negatives to absolute values |
| 10 | Missing values in `start_date`, `channel`, `conversions` | Dropped rows with missing values |
| 11 | 17 fully duplicated rows | Dropped duplicates |
| 12 | `campaign_tag` not matching the channel (`INVALID`, `E-`) | Re-derived the tag from the channel |
| 13 | `conversions` stored as float | Converted to integer |

The result, `marketing_campaign_data_cleaned.csv`, has **1,380 rows and 11 columns** and feeds the Tableau dashboard.

---

## Visualization (Dashboard)

🔗 **Access the interactive dashboard:** [Marketing Performance 2023 on Tableau Public](https://public.tableau.com/app/profile/jaki.al/viz/visualization_progress/Dashboard1)

![Marketing Performance 2023 Dashboard](Dashboard%20and%20Interpretation/Dashboard%201.png)

The dashboard has four parts:

- **Quarter filter + KPI cards:** impressions, clicks, conversions, spend, and campaign count, each with % change vs the previous quarter.
- **Marketing Performance Trend:** conversions per channel per quarter.
- **Conversion Rate by Channel:** 2023 conversion rate for each channel.
- **Summary Table:** 2023 totals per channel.

### KPI Cards per Quarter

Use the **Quarter** filter to switch the KPI cards between quarters. Arrows show the change vs the previous quarter. For spend, red means cost went up and green means cost went down.

**Q1 2023** (baseline, no previous quarter to compare)

![KPI Cards Q1](Dashboard%20and%20Interpretation/Q1.png)

**Q2 2023:** every metric grew, but spend grew fastest (+13.4%) while conversions rose only +5.4%.

![KPI Cards Q2](Dashboard%20and%20Interpretation/Q2.png)

**Q3 2023:** every metric fell (impressions -6.2%, clicks -5.9%, conversions -3.1%). Spend also fell 4.6%, which softened the drop.

![KPI Cards Q3](Dashboard%20and%20Interpretation/Q3.png)

**Q4 2023:** strong recovery (impressions +18.2%, clicks +12.7%, conversions +13.4%, campaigns +15.0%) with spend up only 11.9%.

![KPI Cards Q4](Dashboard%20and%20Interpretation/Q4.png)

### Key Findings

In 2023, marketing produced **66.96M impressions, 1.98M clicks, and 247,709 conversions** from **$2.41M spend** across **1,376 campaigns**, about **$9.74 per conversion**. Out of every 10,000 people who saw an ad, roughly 295 clicked and 37 converted.

| Quarter | Impressions | Clicks | Conversions | Spend | Campaigns |
|---|---|---|---|---|---|
| Q1 | 15,125,375 | 457,563 | 58,543 | $544,850 | 317 |
| Q2 | 17,016,535 | 506,112 | 61,685 | $617,797 | 343 |
| Q3 | 15,959,668 | 476,201 | 59,751 | $589,467 | 333 |
| Q4 | 18,862,269 | 536,857 | 67,730 | $659,572 | 383 |
| **Total** | **66,963,847** | **1,976,733** | **247,709** | **$2,411,686** | **1,376** |

1. **Overall trend is positive, but not smooth.** Q4 was the best quarter: conversions grew 13.4% vs Q3 while spend grew only 11.9%. Q2 was the least efficient (spend +13.4%, conversions only +5.4%; cost per conversion $10.02). Q3 dropped on almost every metric.
2. **Channel comparison.** Conversion rates are close (12.1% to 13.0%), so the real differences are in volume and cost.
   - **Facebook:** largest volume (55K conversions). The main engine.
   - **Instagram:** most efficient (highest conversion rate at 13.0%, lowest cost per conversion, smallest spend at $429K). Room to scale.
   - **Email:** most expensive per conversion (~$10.2) with among the fewest conversions. Needs review.
   - **TikTok:** lowest conversion rate (12.1%) but high volume thanks to a big Q4 push.
   - **Google Ads:** middle of the pack on most measures.
3. **Channels to watch.**
   - **TikTok** jumped to 17,456 conversions in Q4, the highest point of any channel in any quarter. High potential, but it needs to be proven repeatable.
   - **Google Ads** peaked at ~15.4K in Q2, fell in Q3, and stayed at 10,997 in Q4. The riskiest channel.
   - **Facebook** stayed at a high level in Q3 and Q4. A safe anchor.
   - **Email** grew steadily from ~10K (Q1) to ~13K. Healthy and stable.
   - **Instagram** dipped to ~10.3K in Q3 and recovered to ~11.7K, not yet back to its Q1 level.

### Recommendations for 2024

1. **Shift part of the budget to efficient channels, gradually.** Increase Instagram's share and keep Facebook as the backbone. Watch whether cost per conversion holds as spend scales.
2. **Investigate Google Ads and test TikTok before any big reallocation.** Find out what changed in Google Ads after Q2 (keywords, bidding, competition). For TikTok, identify which campaigns drove the Q4 spike so they can be replicated.
3. **Protect efficiency while scaling.** Campaign count rose 21% from Q1 to Q4 (317 to 383) while results per campaign fell. Review low-performing campaigns before adding more, and evaluate Email as the most expensive channel per conversion.

Full write-up: [Interpretasi Dashboard Marketing Performance 2023 (PDF)](Dashboard%20and%20Interpretation/Interpretasi%20Dashboard%20Marketing%20Performance%202023.pdf)

---

## Next Steps and Limitations

### Limitations

- **No revenue data.** The analysis can only measure cost efficiency per conversion, not profitability or ROAS. A channel that is cheap per conversion is not necessarily the most profitable if conversion values differ.
- **Only one year of data.** Seasonal patterns (for example, a Q4 spike from end-of-year shopping) cannot yet be separated from true campaign performance.

### Next Steps

- Add revenue data to calculate **ROAS (Return on Ad Spend)** per channel.
- Add data from previous years to separate seasonality from real campaign performance.

---

## Repository Structure

```
marketing-campaign-performance-2023/
├── Business Request/
│   └── Business Request Evaluasi Marketing Performance 2023.pdf
├── CleaningAndVisualization/
│   ├── Clean_Marketing_Campaign.ipynb
│   ├── marketing_campaign_data_messy.csv
│   ├── marketing_campaign_data_cleaned.csv
│   └── visualization_progress.twb
├── Dashboard and Interpretation/
│   ├── Dashboard 1.png
│   ├── Q1.png ... Q4.png
│   └── Interpretasi Dashboard Marketing Performance 2023.pdf
└── README.md
```
