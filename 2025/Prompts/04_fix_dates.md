# Prompt 04 | Fix booking_date and venue_id

**Notebook:** [`02_Data_Cleaning.ipynb`](../Note_book/02_Data_Cleaning.ipynb)

## 💬 Prompt

```text
booking_date is in 4 different formats:
2025-12-20 14:35
20/12/2025 02:35 PM
20-12-2025 14:35
Dec 20, 2025 14:35
day comes before month (indian format). can you convert all of them to a proper date? for my dashboard i only need the date, not the time.
also venue_id has small letters and spaces sometimes (v012, " V012"), make it like V012.
after that check that dates are only between 15 nov and 31 dec 2025, and that every venue_id exists in the venues file.
```

## ✅ Result

0 blank dates · range 15 Nov – 31 Dec 2025 · 0 unknown venue_id. Accepted.
