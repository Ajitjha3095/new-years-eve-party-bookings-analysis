# Prompt 06 | Clean the money columns

**Notebook:** [`02_Data_Cleaning.ipynb`](../Note_book/02_Data_Cleaning.ipynb)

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

## 🔁 Follow-up prompts (the first answer had a bug)

**Fix 1:** what I saw: _Min price showed ₹0 and ₹1, which is impossible_

```text
something's off. min price is showing 0 and 1. i looked at the rows and "Rs. 5900" became 0.59 😅
i think the dot in "Rs." is being kept so it reads as .5900. can you fix it?
```

**Fix 2:** what I saw: _Only 4 F&B outliers made blank, but step 1 showed 8 weird ones (4 × 1000000 and 4 × -500)_

```text
another thing - in step 1 i saw -500 in fnb_spend but now it shows 500. the minus sign is getting removed so a wrong value looks normal.
can you keep the minus? but "Rs 4,500/-" should still work.
```

**Fix 3:** what I saw: _Error: cannot safely cast float64 to Int64_

```text
getting an error when converting to whole numbers: "cannot safely cast non-equivalent float64 to int64".
i think 4.5k x 1000 gives something like 4499.9999. round it?
```

## ✅ Result

85 blank amounts + 55 blank prices filled · 0 rows where amount ≠ formula · 8 F&B outliers made blank. Accepted after 3 fixes.
