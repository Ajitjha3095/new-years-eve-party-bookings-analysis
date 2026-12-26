# Prompt 09 | Final checks and save

## 💬 Prompt

```text
last step. before i use this in power bi i want to be sure it's right.
can you run these checks with assert, so it stops if something is wrong:
- rows = 5,724 - 120 duplicates - 4 test rows = 5,600
- no duplicate booking_id
- only the clean values in ticket_type, platform, booking_status, city and venue_type
- no cancelled booking with checked_in = Yes
- no blank city / venue_type (means the join worked for every row)
- no blank amount_paid, and no blank entry_hour for people who checked in

then print the numbers for my KPI cards: ticket revenue (confirmed only), F&B revenue, guests, cancellation % and no-show %,
and give me ONE clean file: nye_party_bookings_clean.csv (no index).
```

## ✅ Result

✅ All checks passed. Saved one file: `nye_party_bookings_clean.csv` (5,600 × 15).
