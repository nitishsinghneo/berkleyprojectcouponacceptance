# Will the customer accept the coupon?

Required Assignment 5.1 · Practical Application I

In a survey of **12,684 driving scenarios**, respondents said they would accept **7,210 offers (56.8%)**. Acceptance included taking the coupon immediately or later before it expired. The survey measured stated intent.

[Open the executed Jupyter notebook](coupon_acceptance.ipynb) for the data checks, charts, and comparisons.

## What the survey showed

| Coupon | Responses | Accepted | Rejected | Acceptance |
| --- | ---: | ---: | ---: | ---: |
| Carryout and takeaway | 2,393 | 1,760 | 633 | 73.5% |
| Restaurant under $20 | 2,786 | 1,970 | 816 | 70.7% |
| Coffee house | 3,996 | 1,995 | 2,001 | 49.9% |
| Restaurant $20–$50 | 1,492 | 658 | 834 | 44.1% |
| Bar | 2,017 | 827 | 1,190 | 41.0% |

**Bar offers were more appealing to frequent patrons.** Acceptance was 76.9% among drivers reporting more than three bar visits per month (199 responses), versus 37.1% among those reporting three or fewer visits (1,797 responses). The notebook also checks age, passengers, occupation, and the assignment’s combined conditions. The survey groups monthly visits into ranges, so the notebook shows broad and strict comparisons where a cutoff falls inside a range.

**Coffee offers showed a similar pattern.** Acceptance was 66.0% for people who visited coffee shops at least monthly and 34.6% for less frequent visitors. The gap appeared for both validity periods. Across all coffee scenarios, a one-day offer was accepted 58.4% of the time, compared with 43.2% for a two-hour offer. Same-direction offers had a smaller gap (53.1% versus 49.2%).

## What to test next

- Try carryout and lower-priced restaurant offers in a broad pilot. Track redemption and incremental purchases.
- Randomly compare one-day and two-hour coffee offers within similar trips. Start with people who already visit coffee shops and examine both visit-frequency groups.
- Test bar offers with frequent patrons first. The comparisons come from hypothetical scenarios, so use real redemption data before expanding.

## Run locally

Use Python 3.12 and run these commands from the repository folder.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open `coupon_acceptance.ipynb` and select **Kernel → Restart Kernel and Run All Cells**. The original course CSV is included as `coupons.csv`.

**Data credit.** In-Vehicle Coupon Recommendation (2017), UCI Machine Learning Repository. [Dataset and citation](https://doi.org/10.24432/C5GS4P) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
