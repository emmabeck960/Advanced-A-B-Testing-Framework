# TODO

Tracked work and intentional skips for `ab-testing-cuped`.

## v1 scope

- [x] Repo scaffold
- [x] Day 1 — MovieLens 25M + EDA; ρ=0.71 validity check
- [x] Day 2 — pre/post split, random assignment, +3% injection
- [x] Day 3 — vanilla A/B baseline (p=0.245); CLT/bootstrap validity
- [x] Day 4 — CUPED: 30% CI cut, 2× effective sample, unbiased
- [x] Day 5 — power curves + MDE (vanilla 9.7%, CUPED 6.3%)
- [x] Day 6 — guardrails + Bonferroni/BH correction
- [x] Day 7 — sequential testing (Pocock boundary; mSPRT noted)
- [x] Day 8 — README write-up (results in plain language) + headline plot

## Out of v1 scope (deliberate)

### Real (non-simulated) A/B test
- Cookie Cats companion notebook — nice to have, but demonstrates only basic A/B, not CUPED. v2 if time permits.

### Heterogeneous treatment effects (uplift modeling)
- Separate project scope. CUPED asks "how much did the treatment shift the average?"; uplift asks "who moved most?" Different techniques.

### Switchback / interference experiments
- Requires modeling temporal autocorrelation. Advanced topic; save for v2 or a separate repo.

### Bayesian A/B
- Frequentist stack covers the interview keyword; Bayesian version would be a stretch goal.

## Known limitations to document in README

- **Simulated treatment** — not a real experiment. Mitigated by injecting a known ground-truth effect and validating recovery.
- **MovieLens users are movie raters** — not a real product with real revenue. Metric framing (active_days, sessions) makes this less academic-feeling.
- **Metric distributions may violate t-test normality assumptions** — plan to compare parametric vs bootstrap CIs for the primary metric.

## Decisions locked in

- Dataset: MovieLens 25M
- Pre-period: first 12 months of each qualifying user's history
- Post-period: next 3 months
- Cohort filter: users with ≥ 20 ratings in pre-period (density threshold for CUPED)
- Primary metric: `active_days_per_month` (product-flavored, not `mean_rating`)
  - Monthly, not weekly, because: (1) the post-period is 3 months, so monthly
    gives 3 clean buckets vs 13 noisy weekly ones; (2) MovieLens activity is
    sparse/bursty — weekly would be almost all zeros; (3) MAU-style monthly
    engagement is the industry norm for medium-frequency products.
- Injected effect: +3% relative lift on treatment group's post-period primary metric
