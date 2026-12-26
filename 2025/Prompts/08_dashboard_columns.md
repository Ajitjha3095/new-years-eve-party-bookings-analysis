# Prompt 08 | Add helper columns, join venues, keep only what the dashboard needs

**Notebook:** [`02_Data_Cleaning.ipynb`](../Note_book/02_Data_Cleaning.ipynb)

## 💬 Prompt

```text
data looks clean now. my dashboard is just one page, so i want the clean file small and simple.

add these:
- persons = passes x people per ticket (Couple 2, Stag 1, Female 1, Group of 4 = 4, VIP Table 6)
- price_tier = "Gate Price" if Walk-in, otherwise booked till 15 Dec = "Early Bird", 16-27 Dec = "Regular", 28-31 Dec = "Last Minute"

also i don't want 2 files in power bi. can you join venue_name, venue_type and city from venues into bookings (left join on venue_id)
so everything is in ONE file? make sure the row count stays 5,600 after the join.

then keep only these columns in this order:
booking_id, booking_date, venue_id, venue_name, city, venue_type, ticket_type, persons, price_tier, amount_paid, platform, booking_status, checked_in, entry_hour, fnb_spend
(passes, price, discount were only needed to fill the blanks, i don't need them on the dashboard)
```

## ✅ Result

One table: 5,600 rows × 15 columns (venue details joined in). Accepted.
