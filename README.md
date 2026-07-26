# Bank Marketing — Statistical Modelling

> One dataset, three statistical problems: regression, classification, and joint distribution modelling. The headline finding is that the predictors are weak — and the report says so instead of hiding it.

![R](https://img.shields.io/badge/R-statistical%20modelling-276DC3?logo=r&logoColor=white)
![Models](https://img.shields.io/badge/models-LASSO%20%2F%20GAM%20%2F%20LDA%20%2F%20QDA%20%2F%20NB-brightgreen)
![RMarkdown](https://img.shields.io/badge/R%20Markdown-1890%20lines-75AADB)

## About

An advanced statistical modelling project on the **UCI Bank Marketing** dataset — 4119 phone contacts from a Portuguese bank's telemarketing campaign, 20 predictors covering client demographics, contact parameters and macroeconomic indicators.

The same data is attacked three separate ways, because the point of the course was breadth of method rather than one polished answer:

1. **Regression** — predict call duration from client and economic variables.
2. **Classification** — predict campaign success (`y`) from client age and the Euribor rate.
3. **Joint distribution** — model age and call duration as a bivariate distribution instead of a conditional mean, then check whether that buys anything over plain regression.

The interesting part is what the analysis concludes. The predictors are weak (R² ≤ 0.05), the classes are badly imbalanced (89% / 11%), the log transform doesn't help, and the multivariate *t* loses to the multivariate normal. All four of those are reported as findings with an explanation, not smoothed over. A report where every model works is usually a report that wasn't checked.

## Part 1 — Regression

Target: `duration` (call length in seconds).

- **Exploratory analysis** — numeric summaries, per-variable histograms, correlation matrix, pair plots.
- **80/20 train/test split** before any fitting.
- **Four nested models** — constant baseline, main-effects linear, model with an `age × campaign` interaction, and `log1p(duration)` transformed.
- **Diagnostics** — residual plots and **VIF** for multicollinearity.
- **Test RMSE** for every model, on the original scale.
- **Confidence and prediction intervals** two ways: analytically, and by **bootstrap with 2000 replications**.
- **Automatic model selection** — stepwise forward-backward by AIC, and **LASSO** with cross-validated lambda (`glmnet`).
- **GAM** with smooth terms (`mgcv`) to test whether the age effect is nonlinear.

**Result:** LASSO wins on test RMSE (≈ 270.46 s), but the spread across LASSO, the plain linear model and GAM is 0.1–0.4 s — statistically a tie. So the recommendation splits by purpose: LASSO for prediction, `lm1` for interpretation. The log transform improved residual behaviour and R² *on the log scale*, but after back-transforming, RMSE on the original scale did not improve — so it is explicitly not recommended.

R² stays under 0.05 throughout. The conclusion drawn is the right one: the missing variables are behavioural and contextual, not a better model class.

## Part 2 — Classification

Target: `y` (did the client subscribe), predictors: `age` and `euribor3m`.

Five classifiers spanning the parametric/non-parametric and discriminative/generative grid:

| Model | Family | Test AUC |
| --- | --- | --- |
| Naive Bayes | generative | **0.757** |
| Logistic regression | parametric discriminative | 0.754 |
| LDA | generative | 0.752 |
| QDA | generative | — |
| k-NN | non-parametric discriminative | 0.717 |

- **Feature scaling** applied for k-NN only, correctly — and the same scaling reused for the grid predictions.
- **ROC curves for all five models on one plot**, with AUC as the primary metric.
- **Threshold analysis** on the top two models by AUC, with sensitivity / specificity / precision at a chosen cutoff.
- **Decision regions** visualised in 2D over an `age × euribor3m` grid, plus 1D probability curves at mean Euribor.

**Result:** every model lands at ~89% accuracy, which is exactly the base rate — the majority class share. The report calls this out and moves to AUC. At the default 0.5 threshold, **logistic regression has 0% sensitivity**: it never predicts the positive class. Specificity is 98–100%. That is the class-imbalance problem stated in the clearest possible terms, and it is why accuracy is a useless metric here.

Interpretation stays quantitative: each unit increase in the Euribor rate cuts the odds of success by roughly 39%.

## Part 3 — Joint distribution

Instead of modelling `E[duration | age]`, model the joint distribution of `(age, duration)` directly.

- **Normality testing** and QQ plots for both marginals.
- **Pearson and Spearman correlation** — r = 0.041, rho = 0.028. Essentially independent, which frames everything that follows.
- **Copula-style transformation** — empirical CDFs map both variables to pseudo-observations on [0,1], with the standard adjustment to avoid exact 0 and 1, then to the normal scale.
- **Multivariate normal and multivariate t** fitted on the transformed data, compared by AIC and BIC, with a positive-definiteness check on sigma before simulating.
- **Marginal distribution fitting** — normal vs gamma for age, lognormal vs gamma for duration (duration is strongly right-skewed).
- **Conditional means and medians** computed numerically from both the normal and t models across a range of ages, tabulated and plotted as conditional densities.
- **Head-to-head against linear regression** on a held-out split.

**Result:** the multivariate normal beats the multivariate t on both AIC and BIC — the opposite of the expectation given the heavy right tail in duration. The explanation given is sound: with near-zero dependence, the extra degrees-of-freedom parameter in the t model doesn't earn back its likelihood cost.

Predictive accuracy is a wash — RMSE 271.58 (normal) vs 271.51 (linear), MAE 170.28 vs 170.09. And that is the actual lesson: when two variables are nearly independent, the conditional distribution barely differs from the marginal, so the flexible model has nothing to add. The linear model predicts instantly; the joint model needs ~2.5 s of simulation for the same test set.

## Tech stack

- **R** + **R Markdown** / knitr — one 1890-line document
- `glmnet` — LASSO with cross-validated lambda
- `mgcv` — generalised additive models
- `MASS` — LDA, QDA, stepwise AIC, distribution fitting
- `caret` — k-NN, data partitioning, confusion matrices
- `car` — VIF
- `boot` — bootstrap confidence intervals
- `dplyr`, `readr`, `broom` — data handling and tidy model output
- `ggplot2`, `gridExtra` — plots

## Project structure

```
projektPMSM.Rmd         # The whole analysis — knit this
bank-additional.csv     # UCI Bank Marketing data (semicolon-separated)
```

## Reproducing

The document installs any missing packages itself on first run:

```r
rmarkdown::render("projektPMSM.Rmd")
```

The CSV must be in the working directory. Output is a self-contained HTML report. Note the bootstrap (2000 replications) and the joint-model simulations make a full knit take a few minutes.

## Roadmap

- [x] Exploratory analysis, correlation structure, train/test split
- [x] Linear models with interaction and transformation, residual and VIF diagnostics
- [x] Test RMSE comparison, analytic and bootstrap intervals
- [x] Stepwise AIC, LASSO with CV, GAM
- [x] Five classifiers with ROC/AUC, threshold analysis, decision regions
- [x] Copula-style joint modelling, multivariate normal vs t, marginal fitting
- [x] Conditional characteristics and comparison against linear regression
- [ ] **Handle the class imbalance properly** — SMOTE, class weights, or a cost-optimised threshold. Reporting 0% sensitivity is the honest first step, but the next one is fixing it.
- [ ] **Add predictors to the classification part.** Two variables is a course constraint; `duration`, `pdays` and `poutcome` are known to be the strong signals in this dataset.
- [ ] **Cross-validate the model comparison** — the regression models land within 0.4 s RMSE of each other on a single split, which is inside the noise. `caret::train` with repeated CV would say whether the LASSO edge is real.
- [ ] **Actual copulas** — the empirical-CDF-to-normal-scale route approximates a Gaussian copula by hand; `copula::fitCopula` with a t or Clayton copula would test tail dependence directly
- [ ] Split the 1890-line document into three child Rmd files
- [ ] English version of the write-up

## Acknowledgments

Built for *Advanced Methods of Statistical Modelling* (Pokročilé metódy štatistického modelovania), Faculty of Civil Engineering, STU Bratislava, 2026.

Data: Moro, Cortez & Rita, *A Data-Driven Approach to Predict the Success of Bank Telemarketing*, UCI Machine Learning Repository.

## License

To be decided. For now the code is here for review.
