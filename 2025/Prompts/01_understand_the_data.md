# Prompt 01 | Understand the data (no cleaning yet)

**Notebook:** [`01_Data_Understanding.ipynb`](../Note_book/01_Data_Understanding.ipynb)

## 💬 Prompt

```text
hi, i'm learning data analysis and working on a portfolio project.
i have 2 csv files from a new year's eve party ticket company in india:
- nye_bookings_raw.csv (one row = one booking)
- venues_raw.csv (one row = one venue, joins with bookings on venue_id)
both files are in the folder ../data/raw/ (my notebook is in a different folder). please call the dataframes bookings and venues.

the data is messy but DON'T clean anything yet. first i just want to understand it.
can you give me simple pandas code to:
1. load both files (read everything as text so nothing changes)
2. show rows and columns, and the first few rows
3. count blanks in every column
4. count duplicate rows, and check if there are any test/dummy rows
5. show all the different values in the text columns (ticket type, platform, status, check-in, discount code, city, venue type)
6. show some examples of the messy number columns (price, amount, food spend, passes) and the date/time columns

i'm a beginner so please keep it simple, no functions, and add short comments.
```

## ✅ Result

Ran the code and wrote down every problem I could see → list at the end of `Note_book/01_Data_Understanding.ipynb`.
