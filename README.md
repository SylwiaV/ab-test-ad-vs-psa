# A/B Test: Does the Ad Campaign Increase Conversion?

## Business question
Does showing users an ad (treatment) increase conversion compared with a public service announcement (control)? If so, by how much — and when should ads be shown?

## Data
- **Source:** [Marketing A/B Testing — Kaggle (faviovaz)](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing)
- **588,101 users:** 564,577 in the `ad` group (96%), 23,524 in the `psa` control group (4%)
- **Fields:** test group, converted (yes/no), total ads seen, day and hour with the most ads seen
- **Data quality:** no duplicate user IDs; the 96/4 split is intentional (minimises "lost" ad impressions) and does not bias the test

## Tools
Excel: Power Query (load & data types), PivotTables, two-proportion z-test with Excel formulas

## Results

| Metric | Value |
|---|---|
| Conversion rate — ad | 2.55% |
| Conversion rate — psa | 1.79% |
| Absolute difference | +0.77 pp (95% CI: 0.60–0.94 pp) |
| Relative lift | +43.1% |
| z-statistic / p-value | 7.37 / 1.7 × 10⁻¹³ |

## Key insights
1. **The campaign works:** ads lift conversion by 43% and the effect is statistically significant (p < 0.001).
2. **Only ~30% of ad-group conversions are incremental:** 0.77 pp × 564,577 users ≈ 4,340 extra conversions out of 14,423. About 70% of buyers would have converted without the ad — last-click attribution would credit the campaign with ~3× its true impact.
3. **Timing matters:** conversion is highest on Monday (3.32%) and Tuesday (3.04%) and lowest on Saturday (2.13%) — a 1.6× gap. By hour, it peaks between 15:00–21:00 (2.9–3.1%, max at 16:00) and bottoms out at 2:00–3:00 (0.8–1.0%).

## Conversion by hour of day (ad group)
![Conversion rate by hour of day](images/conversion_by_hour.png)

## Recommendation
- Keep the campaign, but evaluate it on **incremental** conversions, not attributed ones — and keep a small holdout group in future campaigns.
- Test shifting part of the budget to Mon–Tue, 15:00–21:00 and away from night hours — as a follow-up A/B test, not a direct rollout (see limitations).

## Limitations
- "Most ads day/hour" is the day/hour when a user saw the most ads — an observational variable, not randomised. Timing patterns show correlation, not causation.
- No cost or revenue data → lift can't be translated into ROI.
- Unknown campaign context (product, period, market).

## What I'd do next
- Conversion by ad frequency (total ads seen) to find the saturation point
- Power analysis: minimum control-group size needed for a reliable test

## Files
- `01_ab_test_ad_vs_psa.xlsx` — pivot tables and z-test calculations
- `images/` — charts
