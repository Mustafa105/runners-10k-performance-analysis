What makes a runner faster? Predicting 10K times
================

This was a team hackathon in the Quantitative Methods course of my
Master’s (Università degli Studi di Milano, 2026). Here I wrote it up
again on my own and re-checked some of our choices. The course dataset
isn’t included in this repo.

**Data:** 2000 runners to build the model and 300 new runners to test
it. For each runner: age, sex, height, weight, BMI, VO2 max, weekly
kilometres, speed sessions, resting heart rate, experience, stride
length and their 10K time in minutes.

**Tools:** R, linear regression (`lm`), model selection with BIC.

## Results

- On the 300 new runners, the final model is typically off by about
  **4.1 minutes** (RMSE). Just guessing the average time for everyone is
  off by 11.8 minutes, so the model cuts the error by about 66%.
- **Fitness (VO2 max) and how much people run are what matter most.**
  Age and sex alone explain about a quarter of the differences in time
  (adj. R² 0.26). Adding VO2 max and weekly kilometres brings it to
  0.83.

| Model | Predictors | Adj. R² (train) | RMSE on 300 new runners (min) |
|:---|---:|---:|---:|
| Naive: average time for everyone | 0 | \- | 11.83 |
| Age + sex | 3 | 0.257 | 10.17 |
| \+ VO2 max + log(weekly km) | 5 | 0.828 | 4.29 |
| BIC-selected model | 9 | 0.847 | 4.07 |

The final model was chosen automatically (forward selection with BIC)
from all the variables and their squares. It kept 9 terms.

![](images/pred-plot-1.png)<!-- -->

## Things we noticed while exploring the data

![](images/eda-bmi-1.png)<!-- -->

From the BMI formula you’d expect taller people to have a lower BMI, but
in the data it’s the other way round, because taller people are also
heavier.

![](images/eda-vo2-1.png)<!-- -->

VO2 max normally goes down with age, but here it goes slightly up. Our
explanation: the older runners in this sample are probably the ones who
kept training seriously. So we were careful not to read cause and effect
into it.

![](images/eda-mileage-1.png)<!-- -->

Going from 10 to 20 km a week helps much more than going from 60 to 70,
so we used log(weekly km) in the model instead of plain kilometres.

## How we built the model

1.  Started with the variables you’d expect to matter: age, sex, VO2
    max, weekly km.
2.  Checked the assumptions. The errors weren’t constant (Breusch-Pagan
    test), so we used robust standard errors. The RESET test showed some
    non-linear effects were missing.
3.  Let forward selection with BIC choose from all variables and their
    squares (centred first, using the training averages also for the
    test set).
4.  Tested on the 300 runners the model had never seen, and compared
    with just guessing the average.

How each variable affects the 10K time in the final model (holding the
others constant):

| Variable                   | Effect on 10K time (min) | Significant (5%)? |
|:---------------------------|-------------------------:|:-----------------:|
| VO2 max (+1 unit)          |                    -2.04 |        yes        |
| Weekly km (doubling)       |                    -2.78 |        yes        |
| Height (+1 cm, at mean)    |                    -0.01 |        no         |
| BMI (+1, at mean BMI)      |                     0.78 |        yes        |
| Female (vs male)           |                     4.06 |        yes        |
| Age (+1 year, at mean age) |                    -0.07 |        yes        |
| Stride (+1 cm, at mean)    |                    -0.06 |        yes        |

## What I’d do differently now

- **Outliers.** In the hackathon we removed every runner flagged by any
  of three outlier rules, which was 158 runners (7.9% of the data). I
  re-ran it both ways: the test error is 4.02 min with the removal and
  4.07 min without. So it only helped a little. One clear rule would be
  easier to explain than three.
- **Cross-validation** instead of a single train/test split would give a
  more reliable error estimate.
- The RESET test still finds something missing in the final model. Next
  I’d try interactions, for example sex × VO2 max.

## Reproduce

Place the course files `runners_train.csv` and `runners_test.csv` in
`data/` (not included), then:

``` r
rmarkdown::render("analysis.Rmd", output_file = "README.md")
```

------------------------------------------------------------------------

The original analysis was team work. For this write-up I used Claude
Code (AI) to help clean up the R code; the interpretation is mine.
