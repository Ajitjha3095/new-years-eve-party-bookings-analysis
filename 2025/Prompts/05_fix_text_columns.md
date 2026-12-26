# Prompt 05 | Standardise the text columns

**Notebook:** [`02_Data_Cleaning.ipynb`](../Note_book/02_Data_Cleaning.ipynb)

## 💬 Prompt

```text
next the text columns. same thing written many ways. here's what i want each one to become:

ticket_type (25 versions like Couple Pass, Grp 4, Ladies Entry, Male Stag, VIP Table (6 pax)) -> Couple, Stag, Female, Group of 4, VIP Table
platform (24 versions like BMS, Book My Show, Zomato District, Insider, IG, Insta DM, At Gate) -> BookMyShow, District, Paytm Insider, Venue Website, Instagram, Walk-in
booking_status -> Booked / Success = Confirmed, Canceled / Refunded = Cancelled
discount_code -> uppercase, remove spaces and dashes, GRP5 = GROUP5, blank / - / No Code = NONE

lowercase first then .replace() with a dictionary is fine. show value counts after so i can see nothing is left over.
```

## ✅ Result

5 ticket types · 6 platforms · Confirmed / Cancelled · 5 discount codes. Accepted.
