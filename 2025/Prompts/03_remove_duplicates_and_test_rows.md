# Prompt 03 | Remove duplicates and test rows

**Notebook:** [`02_Data_Cleaning.ipynb`](../Note_book/02_Data_Cleaning.ipynb)

## 💬 Prompt

```text
now the bookings file. step 1 showed 120 rows that are exact copies, and 4 rows where booking_id is TEST1, TEST2, TEST3, TEST4 (price 1, venue V000, clearly fake).
can you remove both, and also strip extra spaces from every column? print how many rows got removed so i can match it with what i found.
```

## ✅ Result

5,724 → 5,600 rows · 5,600 unique booking_id. Accepted.
