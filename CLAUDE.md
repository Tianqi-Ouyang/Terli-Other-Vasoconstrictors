# CLAUDE.md — Other Vasoconstrictors Analysis

Analysis of vasoconstrictor pre-exposure and co-exposure impact on HRS response and mortality in the HARMONY terlipressin registry. Shared context (dataset, variables, conventions) is in the parent `CLAUDE.md`.

## Data Request

- `requests/Other Vasoconstrictors Data Request 04102026.docx`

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
- Cohort: exclude patients treated < 48 hours

### Table 5: Multivariable — Concomitant Vasoconstrictors
- Exposure: `Comb_onterli_vasoconstrictors = 4`
- Cohort: exclude patients treated < 48 hours
- Fine-Gray competing risk for transplant

## Rendering

```bash
quarto render docs/
open docs/_site/index.html
```
