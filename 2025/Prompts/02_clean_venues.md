# Prompt 02 | Clean the venues file

**Notebook:** [`02_Data_Cleaning.ipynb`](../Note_book/02_Data_Cleaning.ipynb)

## 💬 Prompt

```text
ok i ran it, thanks. i'm doing the cleaning in a new notebook, so start by loading both files again the same way (as text, from ../data/raw/, names bookings and venues).

i checked the venues file first. this is what i found:
- 6 duplicate rows (126 rows but only 120 unique venue_id)
- extra spaces in venue names
- same city written many ways: New Delhi, delhi, Gurgaon, Bombay, Bangalore, North Goa, GOA, Hyd, Calcutta, Chd...
- venue_type also messy: Night Club, Roof Top Lounge, Rooftop, Hotel, 5 Star Hotel, Brewery Pub, Shack

can you write pandas code to fix venues? i want:
city -> Delhi, Gurugram, Mumbai, Bengaluru, Goa, Pune, Hyderabad, Jaipur, Kolkata, Chandigarh
venue_type -> Club, Rooftop Lounge, 5-Star Hotel, Pub, Beach Shack, Resort
use simple .replace() with a dictionary please, and print a quick check at the end.
```

## ✅ Result

126 → 120 venues · 10 cities · 6 venue types. Accepted.
