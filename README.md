# Clinical AI Drift Monitoring

**Silent Degradation of Predictive Models in Healthcare: A Post-Deployment Surveillance Architecture and Temporal Evaluation in MIMIC-IV**

Bruno Martins Bartolomeu · Universidade Federal de Minas Gerais (PPGIT/UFMG) · [ORCID](https://orcid.org/0009-0001-9542-3086)

Can a model get better at ranking patients by risk while underestimating how many will die in hospital? We examined this question in three ICU mortality models and designed a workflow for investigating changes in their predictions.

When a monitoring alert fires, the workflow starts with two checks. Did the input data change unexpectedly? Have enough outcomes been recorded to evaluate the predictions? The team then investigates possible explanations, records who is responsible for follow-up and decides whether the model needs independent revalidation.

## Study design

The manuscript reports a retrospective study of 43,405 adult patients, including 4,380 in-hospital deaths, in MIMIC-IV v3.1. The analysis used one intensive care stay per patient and a prediction landmark 24 hours after ICU admission. The outcome was subsequent in-hospital mortality.

| Window | Role |
| --- | --- |
| 2008–2013 | Model development |
| 2014–2016 | Reference for monitoring |
| 2017–2019 | Monitoring I |
| 2020–2022 | Monitoring II |

Each patient's possible admission-year interval had to fit within a single window. De-identified dates do not establish exact calendar dates.

The study compares logistic regression, random forest and XGBoost. It also includes an illustration using published oncology results and a separate simulation with generated outcomes. The simulated alerts do not represent clinical events.

## What changed over time

In-hospital mortality rose from 9.85% in the reference period to 12.40% in monitoring II. We kept the models fixed across both periods.

| Model | Reference AUROC | Monitoring II AUROC |
| --- | ---: | ---: |
| Logistic regression | 0.7681 | 0.7985 |
| Random forest | 0.8344 | 0.8416 |
| XGBoost | 0.8357 | 0.8459 |

All three models ranked patients more accurately in monitoring II. Yet each model underestimated mortality on average, and Brier scores increased by 0.0115 to 0.0127. Brier skill improved when measured against a benchmark based on each period’s mortality rate. These differences show why teams should examine calibration, case mix and outcome frequency alongside AUROC. The findings alone cannot establish what caused the changes or whether patients experienced harm.

## Project materials

- [01_data_extraction.ipynb](01_data_extraction.ipynb) contains the data extraction notebook. The notebook alone does not reproduce the full modeling and simulation analyses.
- [LICENSE](LICENSE) describes the terms for the project code.

The manuscript’s supplementary material includes 12 tables and 11 figures covering cohort selection, missing data, model comparisons, simulations and uncertainty estimates. The results above come from the retrospective ICU analysis.

## Access and privacy

The source database is [MIMIC-IV v3.1 on PhysioNet](https://doi.org/10.13026/kpb9-mt58). Access requires individual credentialing and acceptance of the relevant data use agreement. Run data-dependent steps in an authorized environment. Do not upload patient records, row-level predictions, credentials or restricted data to this repository. The code license does not grant access to MIMIC-IV or rights over third-party material.

## Publication status

Manuscript prepared for the *Brazilian Archives of Biology and Technology* (BABT). The retrospective evaluation and simulations do not constitute prospective clinical validation. This project is for research only.
