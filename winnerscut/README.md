# Winner's Cut: Lottery Take-Home Calculator

See what a lottery jackpot is really worth after taxes, or work backward from the amount you want to keep.

## Use it

Open `index.html` in any browser. There's nothing to install.

## Two modes

- **Jackpot → Net:** enter an advertised jackpot and see your take-home pay.
- **Target Net → Jackpot:** enter how much you want to keep, and it finds the jackpot you'd need.

## What it counts

- Games: Fantasy 5, Powerball, Mega Millions, or a custom prize
- Cash lump sum (about 60% of the advertised jackpot for Powerball and Mega Millions; Fantasy 5 always pays cash)
- Federal tax using 2026 IRS single-filer brackets, plus the 24% amount withheld up front
- State and local tax
- Optional attorney or advisor fee, and trust or LLC setup cost

Results are estimates, not tax advice.

<details>
<summary>Advanced details</summary>

- Federal brackets live in `federalTax()` inside `index.html`. Update them each fall when the IRS releases the next year's numbers.
- State rates are in the state table near the top of the script.
</details>
