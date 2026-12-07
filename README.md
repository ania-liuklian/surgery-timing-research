# surgery-timing-research
Statistical analysis of whether surgery start time (hour, early vs late) and weekday are associated with postoperative complications. Probability and Statistics research project at UCU, 2026.

**Primary outcome:** `complication`. 30-day mortality, month and moon phase are shown only as extra descriptive context.

## Approximate project structure

```text
surgery-timing-research/
|-- data/
|   |-- cleaned_data.csv          # output of notebook 01
|   `-- surgery_timing.xlsx
|-- figures/                    # plots 
|-- notebooks/
|   |-- 01_data_preparation.ipynb
|   |-- 02_descriptive_statistics.ipynb
|   `-- 03_hypothesis_testing.ipynb   # z-test and chi-squared test
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in order from the `notebooks/` folder. Notebook 01 creates `data/cleaned_data.csv`, and the later notebooks read that file.

## Dataset

`data/surgery_timing.xlsx` has 32,001 surgeries and 25 variables.

**Source:** the “Surgery Timing” dataset: elective general surgery patients at Cleveland Clinic (2005–2010), from the study by Sessler et al., *Anesthesia & Analgesia* 2011, 113:1423–8. Contributed by Amy Nowacki and available at <https://causeweb.org/tshs/surgery-timing/> (licence CC BY-NC-SA 4.0).

Variables:

- **Patient:** age, gender, race, ASA status, BMI, 8 baseline comorbidities, Charlson index.
- **Risk:** patient risk scores (`mortality_rsi`, `complication_rsi`) and the average outcome rate of each procedure type (`ccsMort30Rate`, `ccsComplicationRate`).
- **Procedure:** procedure group (`ahrq_ccs`, 23 groups).
- **Timing (exposure):** start hour (`hour`, 6–19), day of week (`dow`, Mon–Fri), `month`, `moonphase`.
- **Outcomes:** `complication` (in-hospital complication, 0/1) and `mort30` (death within 30 days, 0/1).

## 01 — Data preparation

- **Quality checks:** missing values, duplicates (none) and the allowed values of the coded variables.
- **Cleaning:**
  - Dropped 13 rows that were missing age, gender or ASA status.
  - Set 4 impossible BMI values (< 12) to missing.
  - BMI (~10% missing) and race (~1.5% missing) stay as NaN, and a `bmi_missing` column flags the missing BMI rows.
- **New variables:**
  - `time_of_day`: early morning 6–9, late morning 9–12, afternoon 12–15, late afternoon 15–19.
  - `afternoon`: 1 if the surgery started at or after 12:00, otherwise 0.
  - `hour_int`: the start hour as a whole number. The one surgery that started at 19:00 is counted with 18:00.
  - Readable labels: `dow_name`, `month_name`, `season`.
  - Patient groups: `age_group`, `bmi_group`.
  - `ahrq_ccs` is renamed to `procedure`.
- **Output:** `data/cleaned_data.csv` with 31,988 rows.

## 02 — Descriptive statistics

- Summary statistics (mean, SD, median, IQR, skewness) for the continuous variables, frequency tables for the categorical variables, comorbidity prevalence and the procedure mix.
- Complication and mortality rates with Wilson 95% confidence intervals: overall, by start hour, time of day, early (< 12:00) vs late (≥ 12:00) start, day of week, month and moon phase.
- A comparison of patient risk and procedure mix across the time-of-day groups, to look for confounding.
- A Spearman correlation matrix.

**Main findings (descriptive only; the main ones are tested in notebook 03):**

- 47% of surgeries start between 6 and 9 a.m. Only 8% start after 15:00.
- The complication rate is 13.3%. 30-day mortality is 0.43% (138 deaths).
- Both outcomes go up later in the day:
  - Complications: 13.1% early morning vs 16.0% late afternoon.
  - Mortality: 0.31% early morning vs 0.95% late afternoon.
- Early (< 12:00) vs late (≥ 12:00) start: complications 12.9% vs 14.3% (n = 22,014 vs 9,974).
- Day of week and month show smaller differences. Moon phase shows no pattern.
- Patients operated on late in the day are sicker (more ASA 3 patients, higher risk scores). Some of the raw difference may therefore come from patient mix.

## 03 — Hypothesis testing (planned)

Significance level α = 0.05 for both tests.

1. **Hypothesis 1: one-sided two-proportion z-test.**
   - H₀: p_late = p_early; H₁: p_late > p_early, with early < 12:00 and late ≥ 12:00.
   - Reject H₀ if Z > 1.645.
   - Report: group sizes, rates, Z, p-value, and the difference in rates with its 95% CI.
2. **Hypothesis 2: Pearson chi-squared test** on the weekday × complication table (5 × 2).
   - H₀: the complication rate is the same on every weekday.
   - df = 4; reject H₀ if χ² > 9.488.
   - Report: observed and expected counts, χ², p-value, Cramér's V and the rate for each weekday.
   - Result: χ² = 33.67, df = 4, p = 8.7 × 10⁻⁷, so H₀ is rejected. Cramér's V = 0.032 (very weak association). Rates range from 11.6% (Tue) to 14.8% (Wed). Figure: `figures/03_chi2.png`.

The data is observational and the tests do not adjust for patient risk, so the results show associations, not causal effects.
