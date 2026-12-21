# StreamWave Churn Risk Analysis

What drives churn risk on a streaming platform? This project cleans a 185-user dataset, tests each possible driver with statistics, and turns the findings into business recommendations.

▶️ **Video walkthrough:** [Watch the walkthrough](https://youtu.be/nmS_gH4bKMU). I explain my thought process and decisions step by step.

![Summary dashboard](dashboard.png)

## The data

185 users, 7 columns: `user_id`, `subscription` (Free / Standard / Premium), `watch_hours_per_week`, `num_devices`, `account_age_months`, `monthly_spend`, `churn_risk_score`.

## What I did

**1. Data preparation**
- Changed `user_id` to text, since it's an identifier, not a number
- Fixed inconsistent plan labels (`free`, `Free`, `STANDARD`) with `.str.strip().str.title()`
- Filled missing values (watch hours: 12, churn risk: 5) with **plan-wise medians**, after checking skew and comparing medians across plans
- Validated the data: no duplicates, no impossible values, and plan matches monthly spend for every user

**2. Analysis**

For each factor I followed the same steps: **hunch → visual → statistical test → second test to confirm → finding**.

| Factor | Visual | Tests | Result |
| --- | --- | --- | --- |
| Watch hours | Scatter + LOWESS trend line | Pearson, Spearman | **Significant**: r = -0.45, ρ = -0.44, p < 0.001 |
| Subscription plan | Box plot by plan | One-way ANOVA, Kruskal-Wallis | No difference: p = 0.27, p = 0.31 |
| Account age | Correlation | Pearson | No link: r = -0.03, p = 0.68 |
| Number of devices | Correlation | Pearson | No link: r = 0.03, p = 0.68 |

## Key findings

1. **Watch hours is the main driver.** Median churn risk falls steadily from **52.5** (0–3 hrs/week) to **26.2** (12+ hrs/week).
2. **34% of users are at risk.** 63 users watch under 6 hours a week. The 0–3 hr group (18 users) is the highest risk.
3. **Plan, account age and devices make no difference** to churn risk.

## Recommendations

1. Flag users watching **under 6 hours a week** as at-risk, starting with the 0–3 hr group.
2. Re-engage them with personalised recommendations and "continue watching" reminders.
3. Avoid blanket discounts, since price showed no link to churn. Test any offer on a small group first (A/B test).
4. Track richer engagement KPIs: days since last watched, sessions per week, completion rate.

## Limitations

- Watch hours explains only about **20%** of churn risk (r² ≈ 0.20). Other drivers are not in this data.
- Correlation shows a link, **not a cause**.
- Small sample (185 users), and some watch-hour bands have under 20 users.

## How to run

```
python -m venv venv
venv\Scripts\activate          # Windows  (Mac/Linux: source venv/bin/activate)
pip install -r requirements.txt
jupyter notebook
```

Then open `streamwave_analysis.ipynb`.

## Tools

Python · pandas · NumPy · SciPy · seaborn · matplotlib · statsmodels · Jupyter