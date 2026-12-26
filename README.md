<div align="center">

# 🎆 New Year's Eve Party Bookings Analysis (India 2025)
### AI-Assisted Data Cleaning (Prompts) + One Dashboard in Power BI, Tableau & Looker Studio

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat&logo=looker&logoColor=white)
![AI Assisted](https://img.shields.io/badge/AI-Assisted%20%2B%20Human%20Verified-8B7CFF?style=flat)
<br>
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/ajitjha01/nye-party-bookings-india-2025)
[![Tableau Public](https://img.shields.io/badge/Live-Tableau%20Public-E97627?style=flat)](https://public.tableau.com/app/profile/ajit.jha/viz/NYE2025PartyBookings/Dashboard1)
[![Looker Studio](https://img.shields.io/badge/Live-Looker%20Studio-4285F4?style=flat)](https://datastudio.google.com/s/oOiAFfvJxkA)
![Time](https://img.shields.io/badge/Built%20in-1%20Working%20Day-F5C542?style=flat)
![Status](https://img.shields.io/badge/Status-NYE%202025%20Complete-success)
![License](https://img.shields.io/badge/License-MIT-green)

**Messy Raw Data → Understand → AI-Assisted Cleaning (9 prompts) → Human Validation → KPI Modelling → 3 BI Tools → Insights**

</div>

An end-to-end analytics project on **New Year's Eve 2025 party bookings in India**: **5,600 bookings, 120 venues and 10 cities**, sold between **15 Nov and 31 Dec 2025**. The raw data had **20 real-world quality issues** across two files. I first asked an AI assistant to **only describe the data, without changing it**, and listed every problem. Then I cleaned it with **9 prompts, one problem per prompt** (Python / pandas), and **checked each result** before moving on. The clean file feeds **one single-page dashboard** that I built by hand, the same way, in **Power BI, Tableau and Looker Studio**, with **matching numbers in all three**. Total time: **about 1 working day (AI + human)**.

> **2 messy files → 1 clean file · 9 documented AI prompts · 3 BI tools · Dataset on Kaggle · ₹6.48 Cr ticket revenue · 14,772 guests · ~1 working day**

---

## 📌 What I Did (in short)

| # | Step | Output |
|:---:|---|---|
| 1 | Asked the AI to describe the raw data first and listed every problem (no cleaning yet) | [Prompt 01](2025/Prompts/01_understand_the_data.md) |
| 2 | Cleaned it one problem at a time with 9 prompts to an AI assistant | [`Prompts/`](2025/Prompts/README.md) |
| 3 | Checked each result (row counts, clean values, totals) before the next prompt | [`Data_Issues_Log.md`](2025/Docs/Data_Issues_Log.md) |
| 4 | Joined 2 files into **1 clean file** with only the columns the dashboard needs | [`nye_party_bookings_clean.csv`](2025/data/clean/nye_party_bookings_clean.csv) |
| 5 | Built the **same one-page dashboard in 3 tools** and matched the numbers | [Power BI · Tableau · Looker](#3-live-dashboards) |
| 6 | Published the clean dataset on **Kaggle** for others to practise | [Kaggle dataset](https://www.kaggle.com/datasets/ajitjha01/nye-party-bookings-india-2025) |
| 7 | Turned the numbers into insights and recommendations for NYE 2026 | [Insights](#10-key-insights) |

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Business Problem and Objectives](#2-business-problem-and-objectives)
3. [Live Dashboards](#3-live-dashboards)
4. [Dataset](#4-dataset)
5. [Data Cleaning Summary](#5-data-cleaning-summary)
6. [Project Workflow](#6-project-workflow)
7. [AI + Human Collaboration](#7-ai--human-collaboration)
8. [KPI Definitions](#8-kpi-definitions)
9. [Dashboard Design](#9-dashboard-design)
10. [Key Insights](#10-key-insights)
11. [Business Recommendations](#11-business-recommendations)
12. [One Dashboard, Three Tools: What Was Different](#12-one-dashboard-three-tools-what-was-different)
13. [Tools and Skills Demonstrated](#13-tools-and-skills-demonstrated)
14. [Repository Structure](#14-repository-structure)
15. [How to Use](#15-how-to-use)
16. [Limitations](#16-limitations)
17. [Future Enhancements](#17-future-enhancements)
18. [Author](#18-author)
19. [License](#license)

---

## 1. Project Overview

### Executive Summary

| Ticket Revenue | F&B Revenue | Guests | Cancellation Rate | No-show Rate |
|:---:|:---:|:---:|:---:|:---:|
| **₹6.48 Cr** | **₹2.00 Cr** | **14,772** | **9.45%** | **14.42%** |

**Five things decision-makers should know**
1. **India books late.** **34% of all bookings came in the last 4 days** (28–31 Dec), and **31 Dec alone had 1,005 bookings**, 18% of the season.
2. **Waiting costs double.** A person paid **₹3,200 at Early Bird** but **₹6,366 at the gate**, about **2×** the price.
3. **Two cities make 41% of the money.** **Mumbai (₹1.42 Cr) and Goa (₹1.26 Cr)** lead all 10 cities.
4. **5-Star Hotels and Clubs earn 66%** of ticket revenue (42.1% + 24.1%).
5. **Instagram bookings cancel the most (19.9%)**, about **2.6×** BookMyShow (7.7%). Cancelled bookings were worth **₹57.9 L**.

---

## 2. Business Problem and Objectives

### Problem Statement
A ticketing company, **"PartyPass India"**, sells New Year's Eve passes for 120 venues (clubs, rooftops, 5-star hotels, pubs, resorts and beach shacks) across 10 cities. Bookings come in from **six channels**, including BookMyShow, District, Paytm Insider, Instagram, venue websites and the gate. Because the data is entered by hand in different systems, it is **messy**: 29 spellings of 10 cities, 4 date formats, prices written as `Rs. 4,500/-` or `4.5k`, duplicate and test rows. The company cannot answer basic questions about NYE night or plan **NYE 2026**.

### Objectives
| # | Business Question | Dashboard Visual |
|---|---|---|
| 1 | How much did NYE night earn, from tickets and from food & drinks? | KPI cards |
| 2 | When do people book? Do they wait until the last day? | Bookings by Date |
| 3 | Which cities earn the most? | Ticket Revenue by City |
| 4 | Which venue types earn the most? | Revenue by Venue Type |
| 5 | How much more does a late buyer pay? | Price Tier (bookings + price per person) |
| 6 | Which booking platform cancels the most? | Platform cancellation rate |
| 7 | How many people bought a ticket but did not come? | No-show KPI |

### Who Can Use This
| Stakeholder | How it helps |
|---|---|
| **Ticketing platforms** | Decide where to push campaigns and which channel needs stricter refund rules |
| **Venues and hotels** | Set price tiers and plan staff for the last-minute rush |
| **Event organisers** | Choose cities and venue types for NYE 2026 |
| **Marketing teams** | Time Early Bird and Last Minute campaigns |

---

## 3. Live Dashboards

| Platform | Access |
|---|---|
| **Tableau Public** | [View Interactive Dashboard](https://public.tableau.com/app/profile/ajit.jha/viz/NYE2025PartyBookings/Dashboard1) · [Workbook `.twb`](2025/Dashboard/NYE%202025%20Party%20Bookings.twb) |
| **Looker Studio** | [View Interactive Dashboard](https://datastudio.google.com/s/oOiAFfvJxkA) |
| **Dataset (Kaggle)** | [View / Download Dataset](https://www.kaggle.com/datasets/ajitjha01/nye-party-bookings-india-2025) |
| **Power BI** | [Download `.pbix`](2025/Dashboard/New%20Year%27s%20Eve%202025.pbix) (open in Power BI Desktop) |

### Dashboard Previews

**Power BI**

![Power BI Dashboard](2025/Screenshots/powerbi_dashboard_2025.JPG)

**Tableau**

![Tableau Dashboard](2025/Screenshots/tableau_dashboard_2025.JPG)

**Looker Studio**

![Looker Studio Dashboard](2025/Screenshots/looker_dashboard_2025.JPG)

---

## 4. Dataset

| Attribute | Detail |
|---|---|
| Type | Realistic **simulated** dataset of Indian NYE party bookings, deliberately made messy for cleaning practice |
| Raw (messy) | [`nye_bookings_raw.csv`](2025/data/raw/nye_bookings_raw.csv): 5,724 rows × 13 columns · [`venues_raw.csv`](2025/data/raw/venues_raw.csv): 126 rows × 4 columns |
| Clean | [`nye_party_bookings_clean.csv`](2025/data/clean/nye_party_bookings_clean.csv): **5,600 rows × 15 columns**, ONE file (venue details joined in) |
| Kaggle | [NYE Party Bookings India 2025](https://www.kaggle.com/datasets/ajitjha01/nye-party-bookings-india-2025): clean file, CC0 (Public Domain), free to download and practise |
| Period | Bookings 15 Nov – 31 Dec 2025 · Event night 31 Dec 2025 |
| Scope | 10 cities · 120 venues · 6 venue types · 5 ticket types · 4 price tiers · 6 platforms |
| Grain | One row per booking (one booking can be 1 to 6 people) |

### Data Dictionary (clean file)

| Column | Description |
|---|---|
| `booking_id` | Booking number (`NYE25001` …) |
| `booking_date` | Date the ticket was booked |
| `venue_id` / `venue_name` | Venue key and name |
| `city` | Mumbai, Goa, Gurugram, Delhi, Bengaluru, Hyderabad, Chandigarh, Pune, Kolkata, Jaipur |
| `venue_type` | 5-Star Hotel, Club, Rooftop Lounge, Resort, Pub, Beach Shack |
| `ticket_type` | Couple, Stag, Female, Group of 4, VIP Table |
| `persons` | People on the booking (passes × people per pass) |
| `price_tier` | Early Bird (≤ 15 Dec), Regular (16–27 Dec), Last Minute (28–31 Dec), Gate Price (walk-in) |
| `amount_paid` | Total paid for the booking (₹) |
| `platform` | BookMyShow, District, Paytm Insider, Instagram, Venue Website, Walk-in |
| `booking_status` | Confirmed / Cancelled |
| `checked_in` | Yes / No (did the guest come?) |
| `entry_hour` | 08 PM, 09 PM, 10 PM, 11 PM, 12 AM+ (blank if not checked in) |
| `fnb_spend` | Food & drinks spend at the party (₹) |

---

## 5. Data Cleaning Summary

| Issue | Example | Fix |
|---|---|---|
| Duplicate rows | 120 exact copies in bookings, 6 in venues | `drop_duplicates()` |
| Test rows | `TEST1` … `TEST4` | Removed |
| City spellings | `Bombay`, `New Delhi`, `Gurgaon`, `Hyd`, `North Goa` (29 versions) | Mapped to 10 cities |
| Venue / ticket / platform spellings | `Night Club`, `Roof Top Lounge`, `BMS`, `IG`, `At Gate` | Mapping dictionaries |
| Four date formats (with time) | `2025-12-23 07:41`, `03-12-2025 09:53`, `25/12/2025 05:20 PM`, `Dec 14, 2025 10:57` | `pd.to_datetime(format="mixed", dayfirst=True)`, date only |
| Money stored as text | `₹4,500`, `Rs. 4500`, `Rs 4,500/-`, `4.5k`, `INR 4500` | Removed symbols, `k` × 1000, converted to numbers |
| Missing amounts | Blank, `NULL`, `-` | Recalculated as price × passes × (1 − discount) |
| Impossible F&B values | `1000000`, `-500` | Valid range 0 – 2,00,000, else blank |
| Check-in flags | `Y`, `1`, `TRUE`, `N`, `0`, blank | Yes / No |
| **Logic error** | **18 cancelled bookings marked as checked in** | Set to No |
| Entry time formats | `22:15`, `10:15 PM`, `22.15`, `31-12-2025 22:15` | Converted to `entry_hour` |
| Two files | Bookings + venues | Left join on `venue_id` → one file (5,600 rows before and after) |

📄 **All 20 issues and their fixes:** [`2025/Docs/Data_Issues_Log.md`](2025/Docs/Data_Issues_Log.md)

---

## 6. Project Workflow

```
Understand → Clean (with AI) → Verify → Reduce to 1 file → Design → Build in 3 tools → Publish
```

| Stage | What was done |
|---|---|
| **Understand** | Asked the AI for shapes, value counts, formats and blanks **before changing anything** ([prompt 01](2025/Prompts/01_understand_the_data.md)) |
| **Clean** | One problem per prompt, in order: venues → duplicates → dates → text → money → check-in → join → save |
| **Verify** | Checked row counts, unique values and totals after every step; `assert` checks at the end (prompt 09) |
| **Reduce** | Kept only the 15 columns the one-page dashboard uses; dropped helper columns |
| **Design** | Planned one page: 5 KPIs, 5 charts, 3 filters, a dark "Midnight Gold" theme |
| **Build** | Built the same dashboard in Power BI (DAX), Tableau (calculated fields) and Looker Studio (calculated fields) |
| **Publish** | Published to Tableau Public and Looker Studio; matched every KPI across the three tools |

### Challenges and Learnings
| Challenge | What I learned |
|---|---|
| The daily line chart merged **15 Nov and 15 Dec** into one point | BI tools group by day number by default. Use the exact, continuous date |
| Guests showed **5,600** instead of **14,772** | A booking is not a person. Count `SUM(persons)`, not rows |
| Price Tier columns showed **guests (5,859)** instead of **bookings (2,022)** | Check which measure sits on each axis; compare with expected numbers |
| Tableau city axis started at **2M**, so small cities looked tiny | Bar charts must start at zero (Edit Axis → Include zero) |
| Price tiers sorted A–Z (Early Bird, Gate, Last Minute, Regular) | Sort by the business order, or by price per person |
| Power BI and Looker cannot show "Cr" in number formats | Text measures in Power BI; a ÷ 1,00,00,000 field in Looker; custom format in Tableau |

---

## 7. AI + Human Collaboration

This project was built **with** AI, not **by** AI. The AI did the cleaning from my prompts. I planned the flow, decided the scope, checked the results, and built all three dashboards by hand.

### 7.1 Who Did What
| Task | AI Assistant | Me (Human) |
|---|---|---|
| Business questions and KPIs | – | ✅ Defined what the dashboard must answer |
| Understanding the data | Suggested checks to run | ✅ Ran them and decided what counts as a problem |
| Prompts | Helped draft the wording | ✅ Edited them, ran them in order, wrote follow-ups when the output was wrong |
| **Data cleaning (pandas)** | ✅ **Cleaned the data from the prompts** | ✅ Gave one problem per prompt and checked each result |
| Scope decisions | – | ✅ One page, one clean file, only the columns the page needs |
| Validation | Ran the `assert` checks asked for in prompt 09 | ✅ Checked row counts and totals, and matched the KPIs in 3 tools |
| **Dashboards (Power BI, Tableau, Looker)** | Step guides and formula help when stuck | ✅ **Built all three by hand** and matched the numbers |
| Insights and recommendations | – | ✅ Interpreted the results for the business |

### 7.2 The Prompts (in the order they were used)
| # | Prompt | Stage |
|---|---|---|
| 01 | [Understand the data (no cleaning yet)](2025/Prompts/01_understand_the_data.md) | 🔍 Understand |
| 02 | [Clean the venues file](2025/Prompts/02_clean_venues.md) | 🧹 Clean |
| 03 | [Remove duplicates and test rows](2025/Prompts/03_remove_duplicates_and_test_rows.md) | 🧹 Clean |
| 04 | [Fix booking_date and venue_id](2025/Prompts/04_fix_dates.md) | 🧹 Clean |
| 05 | [Standardise the text columns](2025/Prompts/05_fix_text_columns.md) | 🧹 Clean |
| 06 | [Clean the money columns](2025/Prompts/06_fix_money_columns.md) | 🧹 Clean |
| 07 | [Check-in and entry time](2025/Prompts/07_checkin_and_entry_time.md) | 🧹 Clean |
| 08 | [Join venues, keep only the dashboard columns](2025/Prompts/08_dashboard_columns.md) | 🧹 Clean |
| 09 | [Final checks and save](2025/Prompts/09_final_check_and_save.md) | ✅ Verify |

### 7.3 How the Output Was Verified
| Check | Result |
|---|---|
| Row count | 5,724 raw → 120 duplicates and 4 test rows removed → **5,600 clean** |
| Duplicate IDs | **0** |
| Unique values | Exactly **10 cities, 6 venue types, 5 ticket types, 6 platforms, 2 statuses** |
| Business logic | **0** cancelled bookings marked as checked in |
| Join | **5,600 rows before and after**, 0 blank cities or venue types |
| KPI cross-check | Same ₹6.48 Cr, 14,772 guests, 9.45% and 14.42% in **Power BI, Tableau and Looker** |
| Filter test | City = Goa → ₹1.26 Cr and 2,164 guests in all three tools |

### 7.4 Time
**About 1 working day in total (AI + human)**, from messy raw data to three published dashboards.
- **AI:** made the cleaning fast. 9 prompts took the data from 2 messy files to 1 clean file.
- **Human:** most of the day went into checking the results, building the same dashboard in Power BI, Tableau and Looker Studio, matching the numbers, and writing the insights.

### 7.5 My Responsible-AI Principles
- **Disclose:** this README states clearly where AI was used. All prompts are public in [`2025/Prompts/`](2025/Prompts/README.md).
- **Verify:** no AI output was used without checking it against the data.
- **Own the decisions:** scope, business rules, KPIs and recommendations are mine.

---

## 8. KPI Definitions

| KPI | Definition | Power BI (DAX) |
|---|---|---|
| **Ticket Revenue** | Amount paid on Confirmed bookings | `CALCULATE(SUM(amount_paid), booking_status = "Confirmed")` |
| **F&B Revenue** | Food & drinks spend | `SUM(fnb_spend)` |
| **Guests** | People on Confirmed bookings | `CALCULATE(SUM(persons), booking_status = "Confirmed")` |
| **Cancellation Rate** | Cancelled ÷ all bookings | `DIVIDE(CALCULATE(COUNTROWS(t), booking_status = "Cancelled"), COUNTROWS(t))` |
| **No-show Rate** | Confirmed but not checked in ÷ Confirmed | `DIVIDE(CALCULATE(COUNTROWS(t), booking_status = "Confirmed", checked_in = "No"), [Confirmed Bookings])` |
| **Price per Person** | Ticket revenue ÷ guests | `DIVIDE([Ticket Revenue], [Guests])` |
| **Last 4 Days %** | Bookings from 28–31 Dec ÷ all bookings | `DIVIDE(CALCULATE(COUNTROWS(t), booking_date >= DATE(2025,12,28)), COUNTROWS(t))` |

**The same logic in the other tools**

| KPI | Tableau | Looker Studio |
|---|---|---|
| Ticket Revenue | `SUM(IF [booking_status] = "Confirmed" THEN [amount_paid] END)` | `SUM(CASE WHEN booking_status = "Confirmed" THEN amount_paid ELSE 0 END)` |
| Cancellation Rate | `SUM(IF [booking_status] = "Cancelled" THEN 1 ELSE 0 END) / COUNT([booking_id])` | `SUM(CASE WHEN booking_status = "Cancelled" THEN 1 ELSE 0 END) / COUNT(booking_id)` |

> Revenue and Guests count **Confirmed** bookings only. Cancellation is measured on **all** bookings; No-show only on **Confirmed** bookings.

---

## 9. Dashboard Design

| Section | Visual | Question it answers |
|---|---|---|
| Filters | 3 dropdowns | City · Venue Type · Ticket Type |
| KPI cards | 5 cards | Ticket revenue, F&B revenue, guests, cancellation, no-show |
| Bookings by Date | Line / area (continuous date) | When do people book? |
| Ticket Revenue by City | Bar (top 2 in gold) | Where is the money? |
| Revenue by Venue Type | Donut | Which venue types lead? |
| Price Tier | Combo: bars (bookings) + line (₹ per person) | How much more do late buyers pay? |
| Platform | Bar (cancellation %) | Which channel cancels the most? |

**Theme "Midnight Gold":** dark navy page (`#0B1026`), dark cards (`#161C3D`), **gold for the most important number** (`#F5C542`), violet for normal bars (`#8B7CFF`), pink for warnings (`#E94C89`). One page, 1280 × 720; every filter updates all KPIs and charts.

---

## 10. Key Insights

### 10.1 Booking Timing
- **34.4%** of bookings came in the last 4 days (28–31 Dec); **31 Dec had 1,005 bookings**.
- Early Bird (till 15 Dec) is still the biggest tier by bookings (41%), so there are **two groups of buyers**: planners and last-minute buyers.

### 10.2 Price Tiers
| Price Tier | Confirmed Bookings | ₹ per Person | Share of Revenue |
|---|---:|---:|---:|
| Early Bird | 2,022 | ₹3,200 | 28.9% |
| Regular | 1,234 | ₹4,272 | 23.7% |
| Last Minute | 1,224 | ₹5,470 | 29.8% |
| Gate Price | 591 | **₹6,366** | 17.6% |

- Last Minute earns the most revenue with **40% fewer bookings** than Early Bird.
- **Early Bird buyers skip the party the most:** **18.9% no-show**, against 4.9% for gate buyers.

### 10.3 Cities and Venues
| City | Ticket Revenue | Share |
|---|---:|---:|
| Mumbai | ₹142.4 L | 22.0% |
| Goa | ₹126.2 L | 19.5% |
| Gurugram | ₹83.6 L | 12.9% |
| Delhi | ₹70.7 L | 10.9% |
| Bengaluru | ₹56.6 L | 8.7% |

- Venue types: 5-Star Hotel **42.1%** · Club 24.1% · Rooftop Lounge 13.7% · Resort 12.9% · Pub 4.6% · Beach Shack 2.5%.
- Couple passes bring **40.1%** of ticket revenue.

### 10.4 Platforms and Cancellations
- Cancellation rate: Instagram **19.9%** · Paytm Insider 11.6% · Venue Website 9.4% · District 9.1% · BookMyShow **7.7%** · Walk-in 0%.
- BookMyShow brings the most revenue (₹1.83 Cr) **and** the lowest online cancellation rate.
- Cancelled bookings were worth **₹57.9 L**.

### 10.5 Party Night
- **68.6%** of checked-in guests entered between **10 PM and midnight**; 10 PM alone had 5,378 guests.
- F&B spend was about **₹1,580 per checked-in guest**.

---

## 11. Business Recommendations

| # | Recommendation | Based on |
|---|---|---|
| 1 | **Add more price steps in the last 4 days** (e.g. 29 Dec, 30 Dec, 31 Dec) instead of one Last Minute price | 34% of bookings and the highest revenue share come in the last 4 days |
| 2 | **Plan staff, entry gates and payments for a 31 Dec rush** | 1,005 bookings on one day; 10 PM entry peak |
| 3 | **Ask Instagram bookings for a non-refundable deposit** or move them to a ticketing platform | 19.9% cancellation vs 7.7% on BookMyShow |
| 4 | **Send reminders and offer transfer/resale to Early Bird buyers** | 18.9% Early Bird no-show; empty spots that cannot be resold |
| 5 | **Focus NYE 2026 inventory on Mumbai, Goa, 5-Star Hotels and Clubs** | 41% of revenue from 2 cities; 66% from 2 venue types |
| 6 | **Sell F&B packages with the ticket** | F&B is only ₹2.00 Cr vs ₹6.48 Cr tickets (≈ ₹1,580 per guest) |

---

## 12. One Dashboard, Three Tools: What Was Different

| Task | Power BI | Tableau | Looker Studio |
|---|---|---|---|
| Measures | DAX (`CALCULATE`) | Calculated fields (`SUM(IF …)`) | Calculated fields (`SUM(CASE WHEN …)`) |
| Show "₹6.48 Cr" | Text measure with `FORMAT` | Custom number format `"₹"0.00" Cr"` | Field ÷ 1,00,00,000 + INR currency |
| Price tier order | Sort axis by Price per Person | Manual sort | Sort by Price per Person |
| Exact daily dates | Turn off the date hierarchy | Green (continuous) exact date | Date type, not month |
| Highlight top bars | Conditional formatting rule | Calculated field on Color | Colour by dimension values |
| Donut | Built-in visual | Dual-axis pie trick | Built-in visual |

---

## 13. Tools and Skills Demonstrated

| Area | Details |
|---|---|
| **Data Understanding** | Prompt-driven profiling: shape, blanks, duplicates, messy formats, before any cleaning |
| **Data Cleaning** | Python / pandas via AI prompts: vectorised `.str` methods, regex, `pd.to_datetime(format="mixed")`, `pd.to_numeric`, mapping dictionaries, left join |
| **Data Validation** | Row-count reconciliation, business-rule checks, `assert` tests |
| **AI Collaboration** | Step-by-step prompting (one problem per prompt), expected results in every prompt, checking AI output, honest disclosure |
| **BI Tools** | Power BI (DAX, conditional formatting, combo charts), Tableau (calculated fields, dual-axis donut, custom ₹ Cr formats), Looker Studio (CASE fields, combo charts, controls) |
| **Analysis** | Booking-timing, price-tier, regional, channel and no-show analysis |
| **Design** | Single-page layout, consistent dark theme, highlight colour for the key message |
| **Business Skills** | KPI design, data-backed recommendations, documentation |

---

## 14. Repository Structure

```
new-years-eve-party-bookings-analysis/
├── 2025/                                         # NYE 2025 (one folder per year)
│   ├── Dashboard/
│   │   ├── New Year's Eve 2025.pbix              # Power BI report
│   │   └── NYE 2025 Party Bookings.twb           # Tableau workbook
│   ├── data/
│   │   ├── clean/
│   │   │   └── nye_party_bookings_clean.csv      # Final dataset (5,600 × 15), used by all dashboards
│   │   └── raw/
│   │       ├── nye_bookings_raw.csv              # Messy bookings (5,724 rows)
│   │       └── venues_raw.csv                    # Messy venues (126 rows)
│   ├── Docs/
│   │   └── Data_Issues_Log.md                    # Every issue found and how it was fixed
│   ├── Prompts/
│   │   ├── README.md                             # Prompt index + AI part / human part
│   │   ├── 01_understand_the_data.md
│   │   ├── 02_clean_venues.md
│   │   ├── 03_remove_duplicates_and_test_rows.md
│   │   ├── 04_fix_dates.md
│   │   ├── 05_fix_text_columns.md
│   │   ├── 06_fix_money_columns.md
│   │   ├── 07_checkin_and_entry_time.md
│   │   ├── 08_dashboard_columns.md
│   │   └── 09_final_check_and_save.md
│   └── Screenshots/
│       ├── looker_dashboard_2025.JPG
│       ├── powerbi_dashboard_2025.JPG
│       └── tableau_dashboard_2025.JPG
├── LICENSE                                       # MIT License
└── README.md                                     # Project documentation (this file)
```

### Year-wise Folder Structure
Each New Year's Eve has its **own folder** (`2025/`). Next year a `2026/` folder will be added with the same structure, so the same prompts and dashboards can compare **NYE 2025 vs NYE 2026**: revenue growth, booking timing, price tiers and platform cancellations.

---

## 15. How to Use

1. **No software needed:** open the live Tableau Public or Looker Studio link in [Section 3](#3-live-dashboards).
2. **Clone the repository:**
   ```bash
   git clone https://github.com/Ajitjha3095/new-years-eve-party-bookings-analysis.git
   ```
3. **Power BI:** open `2025/Dashboard/New Year's Eve 2025.pbix` in Power BI Desktop. If asked, point the data source to `2025/data/clean/nye_party_bookings_clean.csv` (Transform Data → Data source settings) and click Refresh.
4. **Get the data:** download the clean file from [Kaggle](https://www.kaggle.com/datasets/ajitjha01/nye-party-bookings-india-2025) or use `2025/data/clean/`.
5. **Tableau:** open `2025/Dashboard/NYE 2025 Party Bookings.twb`. If asked, use *Edit Connection* to locate the clean CSV.
6. **Practise cleaning:** start from `2025/data/raw/`, try it yourself, then compare with `2025/Docs/Data_Issues_Log.md` and the clean file.
7. **Practise prompting:** give the raw files and the prompts in `2025/Prompts/` to any AI assistant, in order, and check every result, as shown in Section 7.

---

## 16. Limitations

- The dataset is **simulated** (designed to look like real Indian NYE bookings), so the findings show the analytical approach, not real market figures.
- It covers **one night (NYE 2025)**, so year-over-year comparison is not possible yet.
- There is **no cost or margin data**, so profit cannot be measured.
- 8 impossible F&B values were set to blank and could not be recovered.

---

## 17. Future Enhancements

- [x] Publish the clean dataset on **Kaggle** for others to practise
- [ ] Add the **raw (messy) files** to Kaggle for cleaning practice
- [ ] Add **NYE 2026** in a new `2026/` folder and build a year-over-year comparison
- [ ] Add an **F&B and venue capacity** page (spend per guest, sell-out rate)
- [ ] **Forecast** daily bookings for the last week of December
- [ ] Redo the cleaning **myself in a Jupyter notebook** (without AI) and compare the results
- [ ] Rebuild the cleaning in **SQL** as a second approach

---

## 18. Author

**Ajit Jha**  
Analytics Professional | Business Intelligence & Data Analytics

`Data Analytics` • `Business Intelligence` • `Python` • `pandas` • `SQL` • `Power BI` • `DAX` • `Tableau` • `Looker Studio` • `Excel` • `AI-Assisted Analytics` • `Data Visualization`

| Platform | Link |
|---|---|
| Portfolio | [ajitjha.netlify.app](https://ajitjha.netlify.app/) |
| LinkedIn | [linkedin.com/in/ajitjha01](https://www.linkedin.com/in/ajitjha01) |
| GitHub | [github.com/Ajitjha3095](https://github.com/Ajitjha3095) |
| Tableau Public | [public.tableau.com/app/profile/ajit.jha](https://public.tableau.com/app/profile/ajit.jha) |
| Kaggle | [kaggle.com/ajitjha01](https://www.kaggle.com/ajitjha01) |
| Email | [Ajitjha3095@gmail.com](mailto:Ajitjha3095@gmail.com) |

If you find this project useful, explore the live dashboards and consider giving the repository a ⭐.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<sub>Dataset: <a href="https://www.kaggle.com/datasets/ajitjha01/nye-party-bookings-india-2025">NYE Party Bookings India 2025 (Kaggle)</a>, CC0: Public Domain. Simulated dataset created for learning and portfolio purposes. Data cleaning was AI-assisted and human-verified; dashboards, analysis and documentation by Ajit Jha.</sub>
