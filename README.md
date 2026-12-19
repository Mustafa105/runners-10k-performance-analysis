What drives a runner’s 10K time, and how well can we predict it?
================

> **Context:** team hackathon in the *Quantitative Methods* course of my
> Master’s in Digital Innovation & Data-Driven Management (Università
> degli Studi di Milano, 2026). This repository is my own write-up and
> re-analysis of the work. The course dataset is **not redistributed**
> here.
>
> **Tools:** R · `lm` · `lmtest` / `sandwich` (robust standard errors,
> RESET, Breusch–Pagan) · forward stepwise selection with BIC ·
> train/test evaluation

**Data:** 2000 runners for training and 300 new runners for testing,
with age, sex, height, weight, BMI, VO₂ max, weekly mileage, speed
sessions, resting heart rate, running experience, training commitment,
stride length and **10K time in minutes** (the target).

## Key results

1.  **The final model predicts a new runner’s 10K time with a typical
    error (RMSE) of 4.1 minutes**, compared with 11.8 minutes when
    simply guessing the average time. That is a 66% reduction in error
    on data the model had never seen.
2.  **Aerobic fitness (VO₂ max) and training volume are the strongest
    drivers.** Age and sex alone explain about a quarter of the
    variation (adj. R² 0.26); adding VO₂ max and weekly mileage lifts it
    to 0.83.
3.  **Two “surprising” correlations came from confounding and selection,
    not causation** (see EDA below). Checking these before modelling
    kept us from building on misleading relationships.

| Model | Predictors | Adj. R² (train) | RMSE on 300 new runners (min) |
|:---|---:|---:|---:|
| Naive: average time for everyone | 0 | \- | 11.83 |
| Age + sex | 3 | 0.257 | 10.17 |
| \+ VO₂ max + log(weekly km) | 5 | 0.828 | 4.29 |
| BIC-selected model | 9 | 0.847 | 4.07 |

Variables kept by the BIC selection: <code>vo2_max_c</code>,
<code>age_sq</code>, <code>vo2_max_sq</code>, <code>log_wm_c</code>,
<code>height_cm_c</code>, <code>bmi_c</code>, <code>female</code>,
<code>age_c</code>, <code>stride_c</code>.

![](images/pred-plot-1.png)<!-- -->

## Exploratory analysis: three things worth checking first

![](images/eda-bmi-1.png)<!-- -->

**1. A formula is not a data relationship.** BMI falls with height only
if weight is held constant. In real data taller people are heavier, and
that effect dominates.

![](images/eda-vo2-1.png)<!-- -->

**2. Selection effects.** VO₂ max normally declines with age. A weak but
significant positive correlation here most likely means that the older
people in the sample are the ones who kept training seriously. Causal
conclusions from this sample would be wrong.

![](images/eda-mileage-1.png)<!-- -->

**3. Diminishing returns.** Going from 10 to 20 km a week matters much
more than going from 60 to 70, so the model uses log(weekly km).

## Modelling approach

1.  **Benchmark model** with the variables a coach would expect to
    matter (age, sex, VO₂ max, mileage).
2.  **Diagnostics:** Breusch–Pagan test for heteroscedasticity (p =
    2.7e-13), so inference uses **robust (HC1) standard errors**. A
    RESET test (p = 3.1e-21) shows the benchmark misses non-linear
    effects.
3.  **Automatic selection:** forward stepwise with **BIC** over all
    variables plus their squares. Variables are **centred before
    squaring** to limit multicollinearity, and the test set is centred
    with *training* means to avoid leakage.
4.  **Honest evaluation:** performance is measured on 300 runners not
    used for fitting, against a naive baseline.

| Variable                   | Effect on 10K time (min) | Robust SE | p-value |
|:---------------------------|-------------------------:|----------:|--------:|
| VO₂ max (+1 unit)          |                   -2.036 |     0.095 | 1.7e-91 |
| Weekly km (doubling)       |                   -2.776 |     0.468 | 3.6e-09 |
| Height (+1 cm, at mean)    |                   -0.008 |     0.020 | 6.9e-01 |
| BMI (+1, at mean BMI)      |                    0.783 |     0.077 | 1.6e-23 |
| Female (vs male)           |                    4.058 |     0.475 | 2.4e-17 |
| Age (+1 year, at mean age) |                   -0.066 |     0.012 | 6.7e-08 |
| Stride (+1 cm, at mean)    |                   -0.063 |     0.020 | 1.9e-03 |

*Effects are partial: each holds the other variables constant. For
variables with a squared term, the effect shown applies at the average
value.*

## Reflection: what I would do differently

- **Outlier removal.** In the hackathon we removed every runner flagged
  by *any* of three influence rules: 158 runners (7.9% of the data).
  Re-running the pipeline both ways shows a test RMSE of **4.02 min with
  removal vs 4.07 min without**. Removal helped only slightly; a single,
  documented rule (e.g. Cook’s D) would be easier to justify than three
  combined. The lesson is to judge cleaning rules by their effect on
  unseen data.
- **Cross-validation** instead of one train/test split would give a more
  stable error estimate.
- **Residual non-linearity:** the RESET test on the final model (p =
  9.9e-15) still flags some misspecification; interactions (e.g. sex ×
  VO₂ max) would be the next thing to test.

## Reproduce

Place the course files `runners_train.csv` and `runners_test.csv` in
`data/` (not included), then:

``` r
rmarkdown::render("analysis.Rmd", output_file = "README.md")
```

------------------------------------------------------------------------

*Team project: the original hackathon analysis was done as a team. This
repository is my own re-analysis and write-up, prepared with an
AI-assisted workflow (Claude Code). I reviewed the modelling choices and
interpreted the results.*
