# DATA 623 Project — Osteoarthritis Medication & Healthcare Outcomes

An administrative health data analysis examining how medication class (NSAID, Corticosteroid, DMARD) affects hospitalization, length of stay, and 30-day readmission in working-age adults (18–58) with osteoarthritis (OA).

---

## Overview

This project links four administrative health databases to build a patient cohort with OA diagnoses, then models healthcare utilization outcomes by medication exposure group.

**Research question:** Among working-age adults with osteoarthritis, does medication class (NSAID vs. Corticosteroid vs. DMARD) predict differences in hospitalization count, length of stay, or 30-day readmission?

---

## Data Sources

| Dataset | Description | Key Variables Used |
|--------|-------------|-------------------|
| `DAD`  | Discharge Abstract Database (inpatient hospitalizations) | `PHN_ENC`, `ADMIT_DTTM`, `DIS_DTTM`, `LOS`, `DXCODE1–25`, `SEX`, `FISCAL_YR` |
| `NACRS` | National Ambulatory Care Reporting System (ED visits) | `PHN_ENC`, `VISIT_DTTM`, `DISP_DTTM`, `DXCODE1–10` |
| `PIN` | Pharmaceutical Information Network (dispensations) | `PHN_ENC`, `DSPN_DATE`, `SUPP_DRUG_ATC_CODE` |
| `REG` | Registry (demographics) | `PHN_ENC`, `BIRTH_YEAR`, `SEX`, `DEATH_IND`, `FSA`, `OUT_MIGRATION_IND` |

---

## Cohort Definition

- **OA diagnosis** identified using ICD-10 codes `M15–M19` in DAD (DXCODE1–25) and NACRS (DXCODE1–10)
- **Medication exposure** defined via ATC codes in PIN:
  - `M01A`, `M01B` → NSAID
  - `H02` → Corticosteroid
  - `L04`, `M01C` → DMARD
- **Cohort entry** based on first dispensation date in PIN
- **Age filter:** 18–58 years at time of dispensation
- One row per patient (most recent dispensation used for medication class)

---

## Outcomes

| Outcome | Definition | Model |
|---------|------------|-------|
| Hospitalization count | Number of OA-related DAD admissions | Poisson regression |
| Length of stay (LOS) | Days from admission to discharge (log-transformed) | Linear regression |
| 30-day readmission | Any inpatient/ED visit within 30 days of discharge | Cox proportional hazards |

---

## Statistical Models

All models adjust for **age** and use **NSAID as the reference group**.

```r
# Cox regression — 30-day readmission
cox_model <- coxph(Surv(time_to_event, readmit_30d) ~ med_group + age, data = cohort_medicated)

# Poisson regression — hospitalization count
poisson_model <- glm(hosp_count ~ med_group + age, data = cohort_medicated, family = poisson())

# Linear regression — log(LOS)
los_model_log <- lm(log(LOS + 1) ~ med_group + age, data = filter(cohort_medicated, !is.na(LOS)))
```

---

## Outputs

| File | Description |
|------|-------------|
| `plot1_med_group_distribution.png` | Bar chart of patient counts per medication class |
| `plot2_LOS_by_med_group.png` | Violin + boxplot of LOS by medication group |
| `plot3_mean_LOS_CI.png` | Mean LOS with 95% confidence intervals |
| `plot4_outcome_rates.png` | Hospitalization and readmission rates by group |
| `plot5_age_distribution.png` | Age histograms by medication group |
| `model_results_table.pptx` | Formatted regression results table (flextable) |
| `feature_importance.png` | Forest plot of effect estimates across all three models |

---

## Requirements

```r
library(tidyverse)
library(MASS)
library(survival)
library(survminer)
library(broom)
library(flextable)
library(officer)
library(ggplot2)
library(patchwork)
```

---

## Project Structure

```
├── 623_Project.Rmd       # Main analysis notebook
├── DAD.csv               # Inpatient discharge data
├── NACRS.csv             # ED visit data
├── PIN.csv               # Prescription dispensation data
├── REG.csv               # Patient registry / demographics
├── README.md
└── outputs/
    ├── *.png             # Figures
    └── model_results_table.pptx
```

> **Note:** Data files are not included in this repository as they contain identifiable health information.

---

## Notes

- Date parsing uses `%m/%d/%Y %H:%M` format throughout
- Patients with no hospitalization record (NACRS-only) are retained in the cohort with `hosp_count = 0` and `LOS = NA`
- 30-day readmission time window is capped at 30 days; patients not readmitted are censored at day 30
- Age is calculated as dispensation year minus birth year from REG
