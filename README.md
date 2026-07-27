# funnel-dropoff-analysis
Analysis of a signup/checkout funnel to identify the biggest user drop-off stage using Python and Pandas.
# User Funnel Drop-off Analysis

Data Analyst Intern technical assessment — analyzing a signup/checkout event funnel to identify where users drop off, using Python and Pandas.

## Problem

Given event-level data from a signup/checkout flow (`user_id`, `step`, `timestamp`), calculate the conversion rate at each stage and pinpoint the single stage with the biggest user drop-off.

**Funnel stages (in order):**
`visited_site → signup_started → details_filled → email_verified → purchase_completed`

## Approach

1. Loaded the event-level CSV and removed duplicate `(user_id, step)` pairs to avoid inflating counts from repeated events.
2. Grouped by `step` and counted unique users at each stage, preserving the fixed funnel order.
3. Calculated two metrics:
   - **Step conversion %** — users at stage N ÷ users at stage N-1
   - **Overall conversion %** — users at stage N ÷ users at stage 1
4. Identified the stage with the lowest step conversion % as the biggest drop-off point.
5. Visualized user counts per stage with a bar chart.

## Results

| Stage | Users | Step Conversion % | Overall Conversion % |
|---|---|---|---|
| visited_site | 200 | 100.00 | 100.0 |
| signup_started | 150 | 75.00 | 75.0 |
| details_filled | 96 | 64.00 | 48.0 |
| email_verified | 52 | 54.17 | 26.0 |
| purchase_completed | 44 | 84.62 | 22.0 |

**Biggest drop-off:** `details_filled → email_verified` — only ~54% of users who filled in their details went on to verify their email (a ~46% loss), the largest single-stage leak in the funnel.

## Recommendation

The steepest drop happens between filling in details and verifying email. This points to friction in the verification step itself — possibly emails landing in spam, delayed delivery, or an unclear verification flow. Suggested fixes: add a resend-verification prompt, show a "check your spam folder" hint, and consider OTP-based verification as a faster alternative.

## Tools

Python, Pandas, Matplotlib, Google Colab

## Files

- `funnel_dropoff_analysis.ipynb` — full analysis notebook
