# ab-testing-cuped

A portfolio project that runs a **complete A/B test** on the MovieLens 25M
dataset. It goes past the textbook t-test to cover four techniques real
experimentation platforms (Microsoft, Netflix, LinkedIn) rely on:

- **CUPED:** cut the noise using each user's past behavior
- **Power analysis:** what effect sizes can we even detect?
- **Guardrail metrics:** make sure a "win" didn't secretly break something
- **Sequential testing:** check results early without cheating the math

The question: **can proper methodology squeeze more signal out of the same
data?**

**Result:** on 162K users, CUPED cut the confidence-interval width **~30%** vs
the plain t-test on the same data. That's the precision of **~2× the sample
size**, at no extra cost and with no bias. It couldn't make a genuinely small
+3% effect significant, because that effect sits below the test's detection
floor, and the power analysis says exactly why. Guardrails and sequential
testing round out a pipeline that mirrors what a real platform runs.

![Power: CUPED detects smaller effects and needs fewer users](figures/power.png)

> **Status:** complete (7 analysis notebooks + write-up).

---

## Scoreboard

Same experiment (162,541 users, random 50/50 split, a known +3% effect
injected into the treatment group), analyzed four ways:

| Approach | Effect estimate | 95% CI width | p-value | What it adds |
|---|---|---|---|---|
| Unadjusted A/B (vanilla t-test) | +3.8% | 0.0139 | 0.245 | baseline |
| **CUPED-adjusted A/B** | **+3.8%** | **0.0097 (−30%)** | **0.095** | 2× effective sample |
| + Guardrails | — | — | — | no false alarms on 3 safety metrics |
| + Sequential testing | — | — | — | safe early stopping |

*All four are A/B tests. CUPED keeps the same estimate (+3.8%, unbiased) but a
tighter CI. Lower CI width and lower p-value are both better.*

---

## Results

### The setup
- **162,541 users**, split randomly 50/50 into **control** (no change) and
  **treatment** (gets the feature).
- We measure **`active_days_per_month`** — how many days a month a user is
  active. This is the **primary metric**: the thing we're trying to move.
- **The +3% effect is fake — we injected it ourselves.** MovieLens has no real
  experiment, so we multiplied the treatment group's metric by 1.03. Injecting
  a *known* truth lets us check whether the analysis correctly finds it.

### What the numbers mean
- **Effect estimate +3.8%** = treatment users averaged 3.8% more active days
  than control. (Close to the true +3%; the extra 0.8 is random noise.)
  A **+** means treatment is higher, a **−** means lower.
- **95% confidence interval (CI)** = the range the true effect plausibly lives
  in. Narrower is better, because it means a more precise answer.
- **p-value** = the chance of seeing this result if there were really no effect.
  Lower is better; below 0.05 counts as "statistically significant." Ours are
  0.245 and 0.095, both above 0.05, so **not significant**. (This is a
  *probability*, not a standard deviation.)

### CUPED cut the CI ~30% — vs what, and why it matters
- Vanilla CI width = 0.0139. CUPED CI width = 0.0097. That's **30% narrower.**
- CUPED works by using each user's **pre-period** activity (their past 12
  months) to predict their post-period activity, then removing that predictable
  part. Less random noise → tighter CI. **Variance reduction = ρ²**, where
  ρ = 0.71 is the past↔future correlation → **51% of the noise removed.**
- Precision improves only with the *square root* of sample size, so matching a
  30% CI cut by adding users would need **~2× the users.** CUPED gave it for
  free. **And the estimate didn't move (+3.8% either way) — so it's unbiased,
  not just narrower.** (A narrow but shifted CI would be *worse* — confidently
  wrong.)

### Why +3% never reached "significant" — the detection floor
- **Power** = the chance of catching a real effect (aim for **80%**; higher is
  better).
- **MDE (minimum detectable effect / "detection floor")** = the *smallest*
  effect the test can reliably catch. **Lower is better.**
- Our floors: **vanilla 9.7%, CUPED 6.3%.** Our effect is **3%** — *below* both
  floors, so it hides in the noise. Not a bug: 3% is simply too small to see at
  this sample size and noise level. CUPED lowers the floor (9.7 → 6.3) but can't
  reach 3%. To detect 3% you'd need far more users or a less noisy metric.

### Guardrails — did the win break anything?
- Alongside the primary, we test 3 **guardrail metrics** (volume, satisfaction,
  retention) that should *not* get worse. **None were falsely flagged.**
- Testing many metrics is risky: each has a 5% false-alarm chance, so testing
  10 gives a **40% chance of at least one false alarm.** A **multiple-testing
  correction** (Bonferroni / Benjamini-Hochberg) holds it at ~5%.

### Sequential testing — can we peek early?
- Checking results repeatedly and stopping at the first p<0.05 inflates the
  false-alarm rate: 10 peeks → **18%** (should be 5%).
- A **Pocock boundary** (stricter per-look threshold, α*=0.01) brings it back to
  ~5%. Done right, with a real +15% effect it **stopped after ~39% of the data**
  in 98% of runs — faster decisions, valid math.

---

## Choices

- **MovieLens 25M over Cookie Cats / Retail Rocket / Criteo.** CUPED needs
  **dense pre-period per-user history** as its covariate. Cookie Cats is a real
  A/B test but randomizes at install (no pre-period). Retail Rocket is too
  sparse (most users have 1–2 events). Criteo is for uplift modeling, not
  variance reduction. MovieLens has multi-year histories — exactly what CUPED
  needs. (See ρ=0.71 in `01_eda.ipynb`.)
- **Simulated treatment with a known effect.** MovieLens isn't a live
  experiment, so we inject a known +3% and verify the pipeline recovers it.
  This is the same validation the original CUPED paper uses (Microsoft, 2013).
- **Product-flavored metric.** `active_days_per_month` (not `mean_rating`) —
  monthly because the post-period is 3 months and rating activity is sparse
  (MAU-style is the industry norm).

---

## Notebooks

| # | Notebook | What it shows |
|---|---|---|
| 01 | `01_eda.ipynb` | Dataset shape; the ρ=0.71 validity check (will CUPED even help?) |
| 02 | `02_setup.ipynb` | Cohort, pre/post split, random assignment, +3% injection |
| 03 | `03_vanilla_ab.ipynb` | Plain t-test baseline; CLT/bootstrap validity for a 93%-zero metric |
| 04 | `04_cuped.ipynb` | CUPED: 30% CI cut, unbiasedness check |
| 05 | `05_power.ipynb` | Power curves + MDE (vanilla 9.7% vs CUPED 6.3%) |
| 06 | `06_guardrails.ipynb` | Guardrails + multiple-testing correction |
| 07 | `07_sequential.ipynb` | The peeking problem and the Pocock-boundary fix |

---

## Reproduce it

```bash
# Download the dataset (~250 MB compressed, ~1 GB unzipped)
mkdir -p data/raw && cd data/raw
curl -O https://files.grouplens.org/datasets/movielens/ml-25m.zip
unzip ml-25m.zip && cd ../..

uv sync
uv run jupyter lab   # run notebooks 01 → 07 in order
```

Everything runs on a laptop CPU. **Total cost: $0** (public data, no cloud).

---

## What I learned

- **CUPED's value is precision, not significance.** It halved the variance
  (2× effective sample) but couldn't make a genuinely small 3% effect
  significant. Variance reduction and detectability are different things, and
  power analysis is what tells you the latter.
- **"Not significant" is a real answer.** The honest finding here is "3% is
  below this data's detection floor," backed by an MDE number. That's far more
  useful than forcing a green checkmark.
- **A noisy, zero-inflated metric (93% zeros) still works** at scale. The
  Central Limit Theorem keeps the t-test valid even when the raw metric is far
  from bell-shaped; I confirmed it against a bootstrap confidence interval.
- **Most A/B mistakes are procedural, not statistical.** Peeking early and
  testing many metrics both quietly inflate false alarms. The fixes (sequential
  boundaries, multiple-testing correction) are simple once you've seen the
  failure.

---

## License

MIT — see [LICENSE](LICENSE).
