---
name: random-forest-regression
description: Fit, tune, evaluate and interpret a random forest for a numeric response on any tabular dataset, with leakage-safe splitting, a baseline, a negative control and honest uncertainty. Use when the user wants to predict a continuous outcome (price, score, duration, dose) from mixed numeric/categorical columns and wants a defensible random-forest analysis, not just a fitted model.
---

# Random forest regression (reusable analysis skill)

Follow the steps in order. After each step write one sentence stating the decision and why, so the final report can cite it.

## 1. Frame the problem
- Confirm the response is numeric. State the unit and what a "useful" error is in that unit.
- List columns that must NOT be predictors: identifiers, the response itself, anything recorded after the outcome (leakage), near-copies of the response.
- Ask whether the goal is prediction or explanation. Importance scores answer "what does the model rely on", never "what causes the response".

## 2. Read and audit the data (before any modelling)
- Read files with default NA-parsing OFF (pandas: `keep_default_na=False, na_values=['']`). Strings such as "NA", "None", "N/A" are often real category labels.
- Read the data dictionary. For each column with missing-looking entries decide: **absent feature** (code as an explicit "None" level / 0) or **truly unknown** (impute inside the pipeline). Report counts of each.
- Report: n rows, response summary and skewness, numeric vs categorical counts, constant columns, high-cardinality columns, duplicated rows.
- If the response is right-skewed (skew > 1) or spans orders of magnitude, model log(response) and report errors on both scales. Forests do not need scaling of predictors.
- Flag influential or impossible rows. Remove only by a documented rule written before looking at test performance; keep a sensitivity run with them included.

## 3. Split once, then freeze the test set
- Hold out 20 % as a test set (stratify a numeric response by quantile bins). Fix a seed. Never touch the test set for cleaning decisions, tuning, feature selection or importance.
- Build ONE set of CV folds (e.g. `KFold(5, shuffle=True, random_state=seed)`) and reuse it for every model compared.

## 4. Pipeline (all learned steps fitted inside training folds)
- Numeric: median imputation. Categorical: most-frequent imputation, one-hot with `handle_unknown='infrequent_if_exist'` and `min_frequency` about 10. Ordered categories (e.g. Poor<Fair<Good<Excellent) become integers.
- Engineer only features justified by the data dictionary (totals, ages) and say so.

## 5. Baselines
- Always report a mean-only baseline and one regularised linear model on the same folds. A forest that does not beat the linear model is a finding, not a failure.

## 6. Fit and tune
- `RandomForestRegressor(n_estimators>=300, random_state=seed)`. Tune `max_features` (e.g. 0.2, 0.33, 0.5, 1.0) and `min_samples_leaf` (e.g. 1, 3, 5, 10) by CV on the training set only, scoring RMSE of the modelling scale.
- **Check grid edges.** If the best value is the smallest or largest grid value, extend the grid once and re-tune, or state that the optimum may lie outside the grid. An edge that is a natural bound (e.g. `min_samples_leaf=1`, `max_features=1.0`) needs no extension; just report it.
- Report CV mean and fold SD, not just the best mean.

## 7. Evaluate once
- Refit on all training rows with the chosen settings; predict the test set once.
- Report RMSE and MAE in original units, R², and RMSLE (if log-modelled), with a 95 % bootstrap CI over test rows. Compare with the baseline and the linear model using a paired bootstrap difference.
- Inspect errors by response range (quintiles) and by an important group. Look for bias at the extremes (forests shrink toward the mean).

## 8. Checks the agent must run and report
1. **Negative control:** refit the identical pipeline on a shuffled response; test R² must be near 0 (or negative). If not, there is leakage.
2. **Split audit:** no row id in both train and test; no step (imputer, encoder, engineered statistic) fitted on test rows.
3. **Recompute** one headline metric by hand (numpy) and compare with the library value.
4. **Seed sensitivity:** refit the chosen model with 3 other seeds; report the range of test RMSE.

## 9. Interpret
- Permutation importance computed on **CV validation folds** (not the test set), grouped by original column, with the fold SD. Say that correlated predictors share importance.
- Optionally add partial dependence for the top 2-3 columns. Never claim causality.

## 10. Report
Return: data audit table, decisions list, tuning table (with grid edges noted), test metrics with CIs, negative-control and seed results, importance figure, 3-5 sentences of interpretation, and limitations. Do not state a result that was not computed.
