# Data Issues Log | New Year's Eve Party Bookings 2025

Every problem found in the raw data, and how it was fixed in Python (pandas).
Notebooks: [`01_Data_Understanding.ipynb`](../Note_book/01_Data_Understanding.ipynb) → [`02_Data_Cleaning.ipynb`](../Note_book/02_Data_Cleaning.ipynb) · AI prompts: [`Prompts/`](../Prompts/README.md)

**Raw:** 5,724 bookings × 13 columns · 126 venues × 4 columns
**Clean:** one file `nye_party_bookings_clean.csv` · 5,600 rows × 15 columns (venue details joined in, only what the one-page dashboard needs)

## Venues

| # | Column | Issue Found | Fix Applied |
|---|---|---|---|
| 1 | (all) | 6 duplicate rows | `drop_duplicates()` |
| 2 | venue_name | Extra spaces | `.str.strip()` |
| 3 | city | 29 spellings for 10 cities (`Bombay`, `New Delhi`, `Gurgaon`, `Hyd`, `Chd`, `North Goa`) | `.str.title()` + mapping dictionary |
| 4 | venue_type | 20 versions (`Night Club`, `Roof Top Lounge`, `Hotel`, `Brewery Pub`, `Shack`) | Mapped to 6 types |

## Bookings

| # | Column | Issue Found | Rows | Fix Applied |
|---|---|---|---|---|
| 1 | (all) | Exact duplicate rows | 120 | `drop_duplicates()` |
| 2 | booking_id | Test rows `TEST1–TEST4` | 4 | Removed |
| 3 | booking_date | 4 date formats | ~2,500 | `pd.to_datetime(format="mixed", dayfirst=True)`, date only |
| 4 | venue_id | Lowercase and spaces (`v012`, `" V012"`) | 70 | `.str.strip().str.upper()` |
| 5 | ticket_type | 25 spellings for 5 types | 900 | Mapping dictionary |
| 6 | platform | 24 spellings for 6 platforms (`BMS`, `Zomato District`, `IG`, `At Gate`) | 1,000 | Mapping dictionary |
| 7 | booking_status | `Booked`, `Success`, `Canceled`, `Refunded` | 600 | Confirmed / Cancelled |
| 8 | discount_code | `early20`, `EARLY 20`, `NYE-10`, `GRP5`, `No Code`, blank | ~1,300 | Standardised; blanks → NONE |
| 9 | price_per_pass, amount_paid, fnb_spend | `₹4,500`, `Rs. 4500`, `Rs 4,500/-`, `4.5k`, `INR 4500`, `4500.00` | ~2,700 | Cleaned to numbers; `k` × 1000 |
| 10 | amount_paid | Blank / `NULL` / `-` | 85 | price × passes × (1 − discount) |
| 11 | price_per_pass | Blank / `NULL` / `N/A` | 55 | Back-calculated from amount ÷ passes ÷ (1 − discount) |
| 12 | passes | `2 passes`, `2x` | 60 | Extracted the number |
| 13 | fnb_spend | Impossible values `1000000`, `-500` | 8 | Valid range 0–2,00,000, else blank |
| 14 | checked_in | `Y`, `1`, `TRUE`, `N`, `0`, `FALSE`, blank | 1,000 | Yes / No |
| 15 | checked_in | **Cancelled booking marked as checked in** | 18 | Set to No |
| 16 | entry_time | `22:15`, `10:15 PM`, `22.15`, `31-12-2025 22:15` | ~1,700 | Converted to `entry_hour` (08 PM … 12 AM+) |

## Columns added / removed
| Column | Logic |
|---|---|
| persons (added) | passes × (Couple 2, Stag 1, Female 1, Group of 4 → 4, VIP Table 6) |
| price_tier (added) | Walk-in → Gate Price; ≤ 15 Dec → Early Bird; 16–27 Dec → Regular; 28–31 Dec → Last Minute |
| entry_hour (added) | Hour of entry: `08 PM`, `09 PM`, `10 PM`, `11 PM`, `12 AM+` (sorts correctly as text) |
| venue_name, city, venue_type (joined) | Left join from venues on `venue_id` → one file for the dashboard (5,600 rows before and after) |
| passes, price_per_pass, discount_code, entry_time (removed) | Only needed to fill blanks / build the columns above; not used on the dashboard |

## Validation (all passed ✅)
5,600 rows · 0 duplicate IDs · 5,071 Confirmed / 529 Cancelled · Ticket revenue ₹6,47,99,730 · 0 unknown categories · 0 cancelled-but-checked-in · 0 blank city / venue_type after the join.
