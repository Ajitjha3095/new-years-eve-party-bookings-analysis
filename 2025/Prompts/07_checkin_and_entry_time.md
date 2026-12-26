# Prompt 07 | Check-in and entry time

## 💬 Prompt

```text
checked_in is Yes / Y / 1 / TRUE and No / N / 0 / FALSE / blank. make it only Yes or No (blank = No).

also i noticed something weird: some bookings are Cancelled but checked_in says Yes. that can't happen, so set those to No.

entry_time has 4 types: 22:15, 10:15 PM, 22.15 and 31-12-2025 22:15.
on my dashboard i want a chart of guests by entry hour, so instead of the exact time make an entry_hour column like
"08 PM", "09 PM", "10 PM", "11 PM", and "12 AM+" for anyone who came after midnight (so it sorts in the right order).
if checked_in is No then entry_hour should be blank and fnb_spend should be 0.
```

## ✅ Result

18 cancelled-but-checked-in fixed · every checked-in booking has an entry_hour. Accepted.
