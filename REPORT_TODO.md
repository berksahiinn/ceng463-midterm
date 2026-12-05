# Report TODO — parts YOU must write

Interpretation and discussion text is written by the student (exam rule). This file only lists the
questions to answer; it contains no answers. Tick `[x]` when the paragraph is written in `report/main.tex`.

## General (whole report)
- [ ] Title page: name, student ID, public GitHub/Colab link (`main.tex` author block)
- [ ] Section 1: motivation, research questions, dataset descriptions (cite `\cite{telco}`, `\cite{pace1997}`)
- [ ] Section 4: describe the validation scheme in your own words (60/20/20, 5-fold StratifiedKFold on train, Macro-F1, seed 463, test used once)
- [ ] Section 8: LLM Usage Disclosure (tool, purpose, example prompts; source: `LLM_USAGE_LOG.md`)
- [ ] Remove `\nocite{*}` once all references are cited in the text
- [x] Insert Q1 tables/figures into `main.tex` (done 2026-11-25; each has a `% TODO (you)` marker for your text)
- [ ] Final formatting pass: wide tables (resizebox), drop tables you do not discuss, fix `customerID` "most frequent" cell in the audit table
  - tiny tables so far: Tables 1, 5, 7 (Q1), the Q2 tuning / validation / class-weight / misclassified tables, the Q3 tuning and largest-residual tables
  - Q4: tiny tables 26 (depth-3 leaves) and 28 (tree correlation, long column names); Figure 26 (staged curves) is wide and small — consider splitting or making it taller; the `export_text` rules listing breaks across pages
  - Q3 target summary table shows max as 5.0000 (4 decimals) although the value is 5.00001 → use more decimals for that table

> ✅ **Q1a–Q1e text written by the student and placed in `main.tex` (2026-12-05)**, numbers checked against the result
> tables, factual corrections applied. Also done: Section 4 validation scheme. Remaining for Q1: final formatting pass only.

## Q1a — Data audit (notebook `01_Q1_data_leakage.ipynb`, report Section 2)
- [ ] 1. **Imbalance:** exact class ratio; what it implies for metrics (accuracy of the majority-class baseline)
- [ ] 2. **Missing values:** how many, which column, what the affected rows share (`tenure`, `Contract`); unknown vs. structurally missing; is median imputation sensible for them?
- [ ] 3. **Duplicates:** with/without `customerID`; conflicting labels; real identical customers or data errors? groups crossing splits — does it matter?
- [ ] 4. **Anomalies:** impossible/out-of-range values; `tenure == 0`; skewness of `TotalCharges`
- [ ] 5. **Redundancy:** `TotalCharges` vs `tenure × MonthlyCharges` (r = 0.9996) — consequences for LR (collinearity), NB (independence), importance (Q4e); keep or drop?
- [ ] 6. **Problematic predictors:** `customerID`; rare levels; structurally dependent `No internet service` / `No phone service` levels and one-hot encoding
- [ ] 7. **Target relations (train only):** strongest univariate differences in churn rate (descriptive, not causal)
- [ ] State the protocol: descriptive checks on full data, target-related analysis on train only, test never inspected

## Q1b — Split comparison (report Sections 4/5)
- [ ] 1. Exact split sizes and why 7,043 cannot be split exactly 60/20/20
- [ ] 2. Stratified vs random over 200 seeds: mean/max deviation (pp), share > 1 pp; practical importance for val/test of 1,409 rows
- [ ] 3. Deviation vs dataset size: around which n random splitting becomes a problem
- [ ] 4. CV folds: share of `KFold` folds with zero churners at n = 30; effect on Macro-F1 / ROC-AUC (lecture warning)
- [ ] 5. When stratification fails / is not enough: very rare classes, grouped data (`GroupKFold`), time series (`TimeSeriesSplit`), regression (binned target), multi-label
- [ ] 6. Why the class ratio of the test part is not "looking at the test set"

## Q1c — Preprocessing (report Section 2)
- [ ] 1. **Pipeline:** each step (median imputation → standardisation; most-frequent imputation → one-hot `handle_unknown='ignore'`) and why it is there
- [ ] 2. **Fit on train only:** what the learned-statistics table proves; why scaled validation mean/std are close to but not exactly 0/1, and why that is correct
- [ ] 3. **Missing `TotalCharges`:** value given to the 11 rows; is the train median sensible for `tenure = 0`? one alternative (0, `tenure × MonthlyCharges`) and its trade-off
- [ ] 4. **Unseen categories:** what `handle_unknown='ignore'` does; why safer than an error; what information is lost
- [ ] 5. **Scaling sensitivity:** which models change, by how much, and why (distance, regularisation/solver iterations, threshold splits, per-feature Gaussian)
- [ ] 6. **Requirements table:** the *reason* behind each Yes/No per model family; mention Categorical NB (Q2b)
- [ ] 7. **Design decisions:** `SeniorCitizen` as categorical; `TotalCharges` kept (r = 0.9996); one-hot without `drop='first'`

## Q1d — Leakage demo (report Sections 2/5)
- [ ] 1. **Size of the effect:** valid vs INVALID on CV estimate and on validation score; optimism (CV − val) per experiment
- [ ] 2. **Mechanism:** which information from the held-out folds reached training in each INVALID procedure
- [ ] 3. **Pure noise, n = 200 vs 4,225:** why inflation is larger with few rows / many features (multiple comparisons, p ≫ n); what the honest score should be
- [ ] 4. **Real features + noise:** why the effect is smaller; does "small here" make it acceptable?
- [ ] 5. **Target-encoded `customerID`:** why INVALID CV is near-perfect but validation is not; how cross-fitted `TargetEncoder` prevents it; a realistic example
- [ ] 6. **Scaling/imputation on all training rows:** report the (small) difference honestly; why small; why still a violation and when it could matter more
- [ ] 7. **General lesson:** when a CV estimate is trustworthy ("every learned step inside the pipeline")
- [ ] Make sure every INVALID result in the report is labelled "INVALID – demonstration only"

## Q1e — Audit table, protocol diagram, failure modes (report Sections 2/3/6)
- [ ] 1. **Audit table** (`q1e_dataset_audit`): comment on each column with a note; which findings changed a design decision and which did not
- [ ] 2. **Protocol diagram** (Figure `fig:protocol`): walk the reader through it; at which stage each of Q1–Q5 happens
- [ ] 3. **≥ 3 failure modes** that could invalidate results although the code runs — for each: what goes wrong, how it biases results, how it is detected/prevented here (cite evidence: `q1e_duplicates_across_splits`, Q1d, fingerprint, test-set protocol …). Candidate topics are listed in the notebook's Q1e "Points for you" cell
- [ ] Check the protocol diagram renders well in the PDF (Section 3)

## Q2 — Classification and error analysis (notebook `02_Q2_classification.ipynb`)
> ✅ **Q2 text written by the student and placed in `main.tex` (2026-12-05)**, numbers checked against the result tables.
- [ ] 1. **Q2a models:** why a Dummy baseline; why two NB variants and which fits mixed data better; the assumption of each NB
- [ ] 2. **Q2b tuning:** best hyperparameters and what the tuning curves show (C → regularisation, k → bias/variance, var_smoothing, alpha/n_bins); are differences larger than the CV std? Describe the grid extensions (boundary optimum; LogReg plateau) — methodology note is in the notebook
- [ ] 3. **Q2c metrics:** Accuracy vs Macro-F1 for Dummy; which metric(s) should drive model choice for churn and why; best model on validation vs on CV (they differ: GNB vs LogReg)
- [ ] 4. **Q2c curves / confusion matrices:** the two kinds of error per model; what PR shows that ROC hides; why CategoricalNB has high recall but low precision at 0.5
- [ ] 5. **Q2d class weighting:** change in churn recall/precision/Macro-F1 with `balanced`; mechanism; same as moving the threshold?
- [ ] 6. **Q2d threshold:** chosen threshold (0.45) on train OOF and its effect on validation; why not chosen on validation; what the compressed GNB probabilities (≤ 0.65) imply
- [ ] 7. **Q2e errors:** error categories from the 15 misclassified examples and the outcome profile; relation to input features; concrete improvement suggestions
- [ ] State the final-candidate rule (highest validation Macro-F1, fixed before seeing results) and that the test set was not used

## Q3 — Regression, regularization, generalization (notebook `03_Q3_regression.ipynb`)
> ✅ **Q3 text written by the student and placed in `main.tex` (2026-12-05)** (Sections 1.1 California, 2.4, 3, 4, 5.3, 6), numbers checked against the result tables and figures. Telco dataset paragraph in Section 1.1 still open.
- [ ] 1. **Q3a data:** no missing values; target skewness and the cap (592 train rows at 5.00001) and what it means for regression; strongest correlations (MedInc with target; Lat–Lon, AveRooms–AveBedrms); outliers (AveOccup max 1243) and which models they hurt; possible caps in MedInc (15.0001) and HouseAge (52)
- [ ] 2. **Q3b models:** CV RMSE vs Dummy (Dummy RMSE = target std); best DT/RF hyperparameters; why regularized linear models ≈ OLS here; RF boundary + post-hoc sensitivity (max_features 0.125 vs 0.33) and the decision not to change the final model
- [ ] 3. **Q3c complexity:** bias–variance reading of the depth curve (optimum depth 9, train → 0.05 at depth 20); polynomial curves — exploding, highly variable CV (outliers + extrapolation) vs calm validation; effect of the small Ridge penalty; learning curves (Ridge = bias, DT = variance)
- [ ] 4. **Q3d regularization:** CV RMSE vs alpha; Lasso zero counts (0 at tuned alpha; all zero for alpha ≥ 1); coefficient paths and elimination order; correlated pairs in OLS/Ridge/Lasso (opposite signs; L2 shares, L1 selects — and where it did not); note on different alpha scales in sklearn
- [ ] 5. **Q3e metrics:** MAE/RMSE/R² of all models on validation (units: 100,000 USD); final model = RF by the rule
- [ ] 6. **Q3e residuals:** residual plots (cap line, Ridge out-of-range predictions); the 10 largest residuals (8 at the cap; feature extremes); capped vs non-capped residuals; heteroscedasticity (std 0.19 → 0.71) and drift of the mean residual; concrete improvements
- [ ] 7. **Q3 test:** single test result (RMSE 0.494, R² 0.812) next to validation (0.481, 0.825); comment on generalization; state that the test was run once (before the boundary check) and that nothing was changed afterwards
- [ ] State the methodological decisions: RMSE as selection metric, final-model rule (validation RMSE), test with the model trained on train only (not prescribed by the exam text)

## Q4 — Decision trees, bagging, boosting (notebook `04_Q4_trees_ensembles.ipynb`)
> ✅ **Q4 text written by the student and placed in `main.tex` (2026-12-05)** (Sections 3, 4, 5.4, 6), numbers checked against the result tables and figures.
- [ ] 1. **Q4a protocol:** same train split, same 5 folds and Macro-F1 as Q2; no scaling for trees (why); why both Q2 references (GaussianNB = Q2 final candidate, LogReg = best CV)
- [ ] 2. **Q4b tuning:** best DT (entropy, depth 5, leaf 20, ccp_alpha 0); why gini/entropy/log_loss barely differ (log_loss = entropy in sklearn); effect of depth, leaf size and ccp_alpha (all lines merge at ccp_alpha 0.01) in bias–variance terms
- [ ] 3. **Q4b depth-3 tree:** interpret **at least 3 decision paths** (`q4b_tree_depth3_leaves`, rules text); how to read one-hot splits; why leaves with churn rate 0.389 still predict "No"; train vs validation leaf rates; association ≠ causation
- [ ] 4. **Q4c random forest:** best setting; train vs OOB vs validation vs CV (what OOB is and why it agrees); why the number of trees does not overfit
- [ ] 5. **Q4c tree correlation:** Lab 07 formula Var = σ²(ρ + (1−ρ)/B); measured ρ (predictions and errors) did **not** follow the expected order (sqrt/log2 higher than 0.5/None) — report honestly, discuss what the measure captures; single tree vs forest gain (largest error reduction for sqrt/log2, smallest for plain bagging); high error correlation and irreducible error
- [ ] 6. **Q4d boosting:** best AdaBoost / GB settings; learning_rate × n_estimators trade-off (heatmaps); staged curves: GB overfits with high learning rate (peak at 5–7 trees), AdaBoost locked at the majority class at small learning rate, RF flat; sequential error correction (bias) vs independent bagging (variance); why validation peaks are not used for selection
- [ ] 7. **Q4e comparison:** CV vs validation Macro-F1, ROC-AUC, PR-AUC, training/inference time (single refit of the best setting, 1,409 rows; grid-search time not included); GB's CV–validation drop; trees vs simple Q2 models; small differences → Q5c
- [ ] 8. **Q4e importance:** MDI (train, summed over one-hot) vs permutation (validation); **at least 2 misleading cases** with numbers: correlated tenure/TotalCharges/MonthlyCharges (single vs grouped permutation), MDI favouring continuous features (TotalCharges, gender, GB MonthlyCharges negative permutation), one-hot splitting (PaperlessBilling, Contract_Month-to-month), importance ≠ causality; meaning of negative permutation importance and of the error bars

## Q5 — Robustness, statistical comparison, model selection (notebook `05_Q5_robustness_selection.ipynb`)
> ✅ **Q5 text written by the student and placed in `main.tex` (2026-12-05)** (Sections 3, 5.5, 6, 7 incl. Q5e test tables and limitations); red PROVISIONAL note removed; scores/weights justified by the student. Remaining: Section 1 (motivation, research questions, Telco paragraph), Section 8 LLM disclosure, title page, `\nocite{*}`.

### ⚠️ MUST DO before the Q5e freeze / test: interpretability and simplicity scores
- [ ] The scores in the "Student input" cell of Q5d are **PROVISIONAL** (filled from a rubric suggested by Claude on 2026-12-02 because the student asked for a starting point). Review the rubric and every score; change any value you do not agree with (rubric: `CALISMA_NOTLARI.md` → Q5d "Puanlama ölçeği").
- [ ] Review the weights (0.40 / 0.20 / 0.15 / 0.15 / 0.10) and decide whether to keep them.
- [ ] Then set `SCORES_CONFIRMED_BY_STUDENT = True` in that cell (the freeze cell refuses to run while it is `False`), re-run Q5d and only then the freeze cell.
- [ ] **Report:** describe the rubric and justify every score and every weight **in your own words** (Section 7); make sure the report matches the final (confirmed) values in `results/frozen_configs.json`.
- [ ] **LLM Usage Disclosure:** mention that the scoring rubric was discussed with the LLM and that the scores were reviewed/confirmed by you.
- [ ] After confirming: remove the red **PROVISIONAL** note at the start of Section 7 in `main.tex` and recompile (the Q5d tables are regenerated by the notebook).

### Interpretation questions
- [ ] 1. **Q5a CV comparison:** mean ± std per candidate; differences vs fold-to-fold spread; paired fold lines and fold-wins table (LogReg beats every model in ≥ 4 of 5 folds, GNB almost never); folds 2 and 4 hard for all; why the CV means are slightly optimistic (same folds used for tuning); CV ranking vs validation ranking
- [ ] 2. **Q5b robustness:** design (MCAR, nested masks, generated once, same set for all models, trained on clean data); degradation per model for missing values and noise; LogReg most fragile (C = 1000, correlated numeric features), GNB most robust to missing values, kNN/GB insensitive to noise; opposite shifts in the predicted churn share (imputation towards a "typical" customer); limits of the MCAR simulation
- [ ] 3. **Q5c bootstrap:** design (unit = validation example, B = 5000, paired, no refitting); per-model intervals (~±0.027) overlap; only AdaBoost − GB excludes 0; why the paired interval is narrower than a single model's; what the bootstrap does **not** show (training variability, other populations, multiple comparisons over 15 pairs, practical significance)
- [ ] 4. **Q5d multi-criteria:** criteria and their raw measures, min–max normalisation, log10 scale for times, weights, scores (see the MUST DO block above); stability of the winner under ±50% weight changes and 1,000 random weightings; score sensitivity (`q5d_sensitivity_scores`: every score ±1 and two extreme scenarios — when does the winner change?); side effect of min–max normalisation (small raw differences become 0 vs 1; changing one model's score shifts others)
- [ ] 5. **Q5e final selection and test:** frozen rule, selected model, its test result next to validation (with interval), other candidates on test; state that the test was evaluated once and nothing was changed afterwards
- [ ] 6. **Limitations / threats to validity:** single split, selection bias of the CV estimates, small differences between models, synthetic MCAR corruption, subjective criteria and scores, timing noise, threshold 0.5 not tuned, dataset-specific results
