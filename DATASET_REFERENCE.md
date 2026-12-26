# Dataset Reference and Analysis Notes

## Dataset

- **Source:** UCI Machine Learning Repository
- **Source page:** https://archive.ics.uci.edu/dataset/222/bank+marketing
- **Dataset file:** `Bank_Marketing_Dataset.csv`
- **Records:** 45,211
- **Variables:** 17

## Target Variable

- `y = yes`: the customer subscribed to a term deposit.
- `y = no`: the customer did not subscribe.

The observed subscription rate is calculated as subscribed records divided by all dataset records.

## Analysis Decisions

1. The official UCI dataset is preserved as the project CSV.
2. Exact duplicate rows are checked in the notebook.
3. Unknown categories are retained rather than silently removed.
4. No rows are removed in the notebook.
5. The original numerical variables remain unchanged.
6. Derived `age_group` is created only for grouped analysis.
7. Any chart grouping used for readability does not alter the original dataset.

## Important Variables

- Customer profile: `age`, `job`, `marital`, `education`
- Financial and loan status: `default`, `balance`, `housing`, `loan`
- Campaign details: `contact`, `day`, `month`, `duration`, `campaign`
- Previous history: `pdays`, `previous`, `poutcome`
- Target: `y`

## Duration Limitation

Call duration is observed during or after the call. It may be strongly related to the final outcome, but it is not a clean pre-call targeting variable. The notebook uses it for post-call analysis and documents this leakage limitation.

## Interpretation Rule

The analysis reports observed associations. It does not prove that age, job, education, balance, communication method, contact frequency or duration caused subscription.

