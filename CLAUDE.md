# CLAUDE.md — Other Vasoconstrictors Analysis

Analysis of vasoconstrictor pre-exposure and co-exposure impact on HRS response and mortality in the HARMONY terlipressin registry. Shared context (dataset, variables, conventions) is in the parent `CLAUDE.md`.

## Data Request

- `requests/Other Vasoconstrictors Data Request 04172026_v1.docx` (current)
- `requests/Other Vasoconstrictors Data Request 04102026_v1.docx` (superseded)

### Cohort definition (for Tables 4 & 5)
"Early-discontinuation exclusion" = exclude patients with `discont_terli_day1 == 1 OR discont_terli_day2 == 1`.
Replaces the older "<48 hours treatment" language.

## Project-Specific Derived Variables

- `Comb_preterli_vasoconstrictors`: pre-terlipressin vasoconstrictor combination
  - 1 = midodrine >= 2 days
  - 2 = octreotide >= 2 days
  - 3 = norepinephrine >= 2 days
  - 4 = midodrine + octreotide >= 2 days each
- `Comb_onterli_vasoconstrictors`: concurrent vasoconstrictor on day 0-1
  - 1 = midodrine (day 0 or 1)
  - 2 = octreotide (day 0 or 1)
  - 3 = norepinephrine (day 0 or 1)
  - 4 = all three concurrent
- `icu_los`: ICU length of stay (`days_to_icu_dc - days_to_icu_admit`)
- `Crystalloid_before_terli`: total crystalloid volume (`saline_vol_before_terli + lr_volume_before_terli + other_cryst_before_terli`)

## Analyses

### Table 1: Demographics by Pre-Exposure (Comb_preterli_vasoconstrictors)
- Cohort: all patients (n=234)

### Table 2: Multivariable — Midodrine + Octreotide on HRS Response
- Exposure: `Comb_preterli_vasoconstrictors = 4`
- Outcomes: `hrs_responders_cat_2`, `hrs_responders`, `HRS_reversal_new`, `time_to_death_status`
- Covariates: `scr_terli_day0`, `age`, `race`, `hispanic`, `admit_meld_3`, `albvolume_before_terli`, `Crystalloid_before_terli`
- Sensitivity: `Comb_preterli_vasoconstrictors = 1 & 2`

### Table 3: Multivariable — Norepinephrine on HRS Response
- Exposure: `ne_before_terli`
- Same outcomes and covariates as Table 2
- Fine-Gray competing risk for transplant

### Table 4: Demographics by Co-Exposure (Comb_onterli_vasoconstrictors)
- Cohort: exclude `discont_terli_day1 == 1 OR discont_terli_day2 == 1`

### Table 5: Multivariable — Concomitant Vasoconstrictors
- Exposure: `Comb_onterli_vasoconstrictors == 4`
- Cohort: exclude `discont_terli_day1 == 1 OR discont_terli_day2 == 1`
- All 4 models: **Fine-Gray competing risk (liver transplant)**
- Covariates: `scr_terli_day0`, `age`, `race`, `hispanic`, `admit_meld_3`
- Outcomes:
  - Model 1: `hrs_responders_cat_2`
  - Model 2: `hrs_responders`
  - Model 3: `HRS_reversal_new`
  - Model 4: `time_to_death_status` (90-day mortality)

## Rendering

```bash
quarto render docs/
open docs/_site/index.html
```
