# Prompt 06 | Clean the money columns

## 💬 Prompt

```text
this one's the hardest. price_per_pass, amount_paid and fnb_spend have values like:
₹4,500 / Rs. 4500 / Rs 4,500/- / 4.5k / INR 4500 / 4500.00
and blanks written as NULL, N/A, -

please convert them to numbers (4.5k means 4500). same steps for all 3 columns, so maybe just a for loop? no def please.

also:
- passes has "2 passes", "2x", " 2" -> just the number
- make a discount_pct column: EARLY20 = 20, NYE10 = 10, INSTA15 = 15, GROUP5 = 5, NONE = 0
- amount_paid is blank in some rows, fill it as price_per_pass x passes x (1 - discount_pct/100)
- price_per_pass is blank in some rows, work it backwards from amount_paid (prices are always in 100s so round to nearest 100)
- fnb_spend has 1000000 and -500 in a few rows. one booking can't spend 10 lakh on food, so anything below 0 or above 2,00,000 = blank
```

## ✅ Result

85 blank amounts + 55 blank prices filled · 0 rows where amount ≠ formula · 8 F&B outliers made blank. Accepted.
