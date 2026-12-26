# 💬 Prompts | How AI was used to clean the data

The data was cleaned with the help of an AI assistant. These are the prompts, in the order they were used.

**Flow:** first **understand** the data (no cleaning) → write down the problems → **clean** one problem per prompt → check every result → join venues into bookings and keep only the columns the one-page dashboard needs (one file) → final checks.

| # | Prompt | Stage |
|---|---|---|
| 01 | [Understand the data (no cleaning yet)](01_understand_the_data.md) | 🔍 Understand |
| 02 | [Clean the venues file](02_clean_venues.md) | 🧹 Clean |
| 03 | [Remove duplicates and test rows](03_remove_duplicates_and_test_rows.md) | 🧹 Clean |
| 04 | [Fix booking_date and venue_id](04_fix_dates.md) | 🧹 Clean |
| 05 | [Standardise the text columns](05_fix_text_columns.md) | 🧹 Clean |
| 06 | [Clean the money columns](06_fix_money_columns.md) | 🧹 Clean |
| 07 | [Check-in and entry time](07_checkin_and_entry_time.md) | 🧹 Clean |
| 08 | [Add helper columns, join venues, keep only what the dashboard needs](08_dashboard_columns.md) | 🧹 Clean |
| 09 | [Final checks and save](09_final_check_and_save.md) | 🧹 Clean |

## 🤖 AI part
- Did the cleaning from the prompts (pandas), one step at a time.
- Ran the final checks asked for in prompt 09 and returned one clean file.

## 🧑 Human part
- Planned the flow: understand the data first, then clean one problem per prompt.
- Put the expected result into each prompt (row counts, clean values) and checked the AI's answer against it before moving on.
- Decided the scope: one-page dashboard, ONE clean file, only the columns that page needs (prompt 08).
- Built all three dashboards (Power BI, Tableau, Looker Studio) myself and matched the KPIs across them.

**Time:** about 1 working day in total, AI + human, from raw data to three published dashboards.
