# Prompt 01 | Understand the data (no cleaning yet)

## 💬 Prompt

```text
hi, i'm learning data analysis and working on a portfolio project.
i have 2 csv files from a new year's eve party ticket company in india:
- nye_bookings_raw.csv (one row = one booking)
- venues_raw.csv (one row = one venue, joins with bookings on venue_id)
i've attached both files. please call them bookings and venues.

the data is messy but DON'T clean anything yet. first i just want to understand it.
can you use simple pandas to:
1. load both files (read everything as text so nothing changes)
2. show rows and columns, and the first few rows
3. count blanks in every column
4. count duplicate rows, and check if there are any test/dummy rows
5. show all the different values in the text columns (ticket type, platform, status, check-in, discount code, city, venue type)
6. show some examples of the messy number columns (price, amount, food spend, passes) and the date/time columns

i'm a beginner so please keep it simple and explain what you find in plain words.
```

## ✅ Result

Read the output and listed every problem → this list became the cleaning plan for prompts 02–09 (full list: [`Docs/Data_Issues_Log.md`](../Docs/Data_Issues_Log.md)).
