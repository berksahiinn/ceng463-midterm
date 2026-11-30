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
- [ ] 1. **Q2a models:** why a Dummy baseline; why two NB variants and which fits mixed data better; the assumption of each NB
- [ ] 2. **Q2b tuning:** best hyperparameters and what the tuning curves show (C → regularisation, k → bias/variance, var_smoothing, alpha/n_bins); are differences larger than the CV std? Describe the grid extensions (boundary optimum; LogReg plateau) — methodology note is in the notebook
- [ ] 3. **Q2c metrics:** Accuracy vs Macro-F1 for Dummy; which metric(s) should drive model choice for churn and why; best model on validation vs on CV (they differ: GNB vs LogReg)
- [ ] 4. **Q2c curves / confusion matrices:** the two kinds of error per model; what PR shows that ROC hides; why CategoricalNB has high recall but low precision at 0.5
- [ ] 5. **Q2d class weighting:** change in churn recall/precision/Macro-F1 with `balanced`; mechanism; same as moving the threshold?
- [ ] 6. **Q2d threshold:** chosen threshold (0.45) on train OOF and its effect on validation; why not chosen on validation; what the compressed GNB probabilities (≤ 0.65) imply
- [ ] 7. **Q2e errors:** error categories from the 15 misclassified examples and the outcome profile; relation to input features; concrete improvement suggestions
- [ ] State the final-candidate rule (highest validation Macro-F1, fixed before seeing results) and that the test set was not used

## Q3 – Q5
_(added as each question is completed)_
