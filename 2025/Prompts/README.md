# 💬 Prompts | How AI was used to clean the data

The data was cleaned with the help of an AI assistant. These are the prompts, in the order they were used.

**Flow:** first **understand** the data (no cleaning) → write down the problems → **clean** one problem per prompt → check every output → join venues into bookings and keep only the columns the one-page dashboard needs (one file) → final checks.

| # | Prompt | Stage | Follow-ups |
|---|---|---|---|
| 01 | [Understand the data (no cleaning yet)](01_understand_the_data.md) | 🔍 Understand | - |
| 02 | [Clean the venues file](02_clean_venues.md) | 🧹 Clean | - |
| 03 | [Remove duplicates and test rows](03_remove_duplicates_and_test_rows.md) | 🧹 Clean | - |
| 04 | [Fix booking_date and venue_id](04_fix_dates.md) | 🧹 Clean | - |
| 05 | [Standardise the text columns](05_fix_text_columns.md) | 🧹 Clean | - |
| 06 | [Clean the money columns](06_fix_money_columns.md) | 🧹 Clean | 3 |
| 07 | [Check-in and entry time](07_checkin_and_entry_time.md) | 🧹 Clean | 1 |
| 08 | [Add helper columns, join venues, keep only what the dashboard needs](08_dashboard_columns.md) | 🧹 Clean | - |
| 09 | [Final checks and save](09_final_check_and_save.md) | 🧹 Clean | - |

## 🐞 Where the AI got it wrong
4 bugs in the first answers were caught by checking the outputs, and fixed with a follow-up prompt:

| Bug | How it showed up | Prompt |
|---|---|---|
| `Rs. 5900` became 0.59 (dot from "Rs." kept) | Min price ₹0 / ₹1 | [06](06_fix_money_columns.md) |
| `-500` became 500 (minus removed) | 4 outliers instead of 8 | [06](06_fix_money_columns.md) |
| `4.5k × 1000` = 4499.999… | Int64 conversion error | [06](06_fix_money_columns.md) |
| `31-12-2025 22:20` cut to `25 22:20` | to_datetime error | [07](07_checkin_and_entry_time.md) |

## 🧑 Human part
- Ran every cell in Jupyter and read every output.
- Checked the outputs against the problems found in step 01, and caught the 4 bugs above.
- Decided to merge everything into one file and which columns the one-page dashboard needs (prompt 08), and added the final `assert` checks (prompt 09).
- Built all dashboards myself.
