# Clinical AI Drift Monitoring

**Post-deployment surveillance of predictive models in healthcare using real-world clinical data.**

## Overview

This independent research project investigates silent degradation in clinical prediction models: the deterioration of predictive or clinical performance despite continued technical availability. It proposes a surveillance architecture connecting statistical signals, clinical evidence, accountable decisions and model revalidation.

## Research question

How can temporal degradation in clinical prediction models be detected and translated into traceable post-deployment decisions?

## Objectives

- Investigate temporal changes in model discrimination, calibration and threshold-specific performance.
- Compare distribution-based and outcome-based monitoring strategies.
- Evaluate the relationship between input drift and observed performance degradation.
- Specify an auditable surveillance architecture integrating technical monitoring and clinical governance.

## Dataset

[MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/) — credentialed, deidentified, real-world clinical data from Beth Israel Deaconess Medical Center.

The proposed cohort comprises adults at their first ICU stay, alive and still in the ICU at the 24-hour prediction landmark. The target is subsequent in-hospital mortality during the index hospitalization. Only information available by the landmark will be used as predictors. The cohort will be constructed independently of previous dissertation analyses.

No synthetic patient data will be used. Individual-level MIMIC-IV records must not be uploaded to this repository. Access requires individual PhysioNet authorization and compliance with the applicable data use agreement.

## Proposed experimental design

1. Extract and characterize the eligible cohort.
2. Define non-overlapping temporal cohorts using `anchor_year_group` and the relationship between admission year and `anchor_year`; exclude ambiguous temporal assignments when necessary.
3. Fit preprocessing and models on development data only; select hyperparameters and the operating threshold using separate validation data.
4. Freeze the pipeline and evaluate later temporal cohorts without refitting.
5. Quantify drift, performance changes and uncertainty relative to a fixed reference.
6. Compare monitoring strategies and document illustrative governance decisions.

The shifted MIMIC-IV dates will not be interpreted as exact calendar dates. Retrospective temporal evaluation is not equivalent to prospective deployment or clinical validation.

## Candidate models and metrics

| Dimension | Proposed methods |
| --- | --- |
| Prediction | Logistic regression, Random Forest, XGBoost |
| Input drift | PSI, Kolmogorov–Smirnov statistic, Jensen–Shannon divergence |
| Discrimination | AUROC, AUPRC |
| Calibration | Brier score, calibration intercept and slope, reliability curves |
| Clinical operating point | Sensitivity, specificity, false-negative rate, alert burden |
| Uncertainty | Confidence intervals and sample-size checks |
| Equity | Subgroup performance where sample sizes permit |

Input drift alone does not establish concept drift or clinical deterioration. Alert thresholds and minimum evidence requirements will be specified before evaluating held-out temporal cohorts. Detection delay and false-alert rates will be reported only if defensible reference events and temporal resolution are available.

## Proposed surveillance architecture

```mermaid
flowchart TD
    A[Clinical data and inference] --> B[Data integrity and observability]
    B --> C[Statistical drift monitoring]
    C --> D[Outcome maturity and clinical performance]
    D --> E[Governance and documented decision]
    E --> F[Intervention and independent revalidation]
    F --> B
```

Cross-cutting requirements: version control, auditability, privacy, human oversight and patient safety. Insufficient outcome maturity must be recorded as not evaluable rather than interpreted as evidence of stability.

## Planned repository structure

```text
clinical-ai-drift-monitoring/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── config/
├── sql/
│   └── cohort_extraction.sql
├── notebooks/
│   ├── 01_cohort.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_temporal_validation.ipynb
│   ├── 05_drift_monitoring.ipynb
│   └── 06_clinical_performance.ipynb
├── src/
├── tests/
├── architecture/
├── results/
├── figures/
└── manuscript/
```

## Reproducibility and data governance

The implementation will document dataset version, cohort eligibility, feature definitions, temporal assignment, random seeds, software versions, model parameters and evaluation thresholds. Raw data, patient-level extracts, predictions, credentials and restricted derived artifacts must remain in an authorized local environment. Only outputs permitted by the data use agreement will be shared. Institutional ethics and governance requirements will be checked before analysis.

## Research status

- [x] Research question and initial architecture defined
- [ ] Cohort extraction and eligibility checks
- [ ] Exploratory analysis
- [ ] Model development and temporal evaluation
- [ ] Drift and clinical performance monitoring
- [ ] Architecture evaluation
- [ ] Reproducibility checks and manuscript revision

No experimental results are claimed at this stage.

## Manuscript

**Silent Degradation of Predictive Models in Healthcare: A Proposed Architecture for Post-Deployment Surveillance**

Target journal: Journal of Health Informatics (JHI), Brazilian Society of Health Informatics (SBIS). Manuscript under development; not accepted or published.

## Author

**Bruno Martins Bartolomeu**  
Federal University of Minas Gerais (UFMG) — PPGIT  
ORCID: [0009-0001-9542-3086](https://orcid.org/0009-0001-9542-3086)

## References

- Gama et al. A survey on concept drift adaptation. DOI: [10.1145/2523813](https://doi.org/10.1145/2523813).
- Van Calster et al. Calibration: the Achilles heel of predictive analytics. DOI: [10.1186/s12916-019-1466-7](https://doi.org/10.1186/s12916-019-1466-7).
- NIST. AI Risk Management Framework. DOI: [10.6028/NIST.AI.100-1](https://doi.org/10.6028/NIST.AI.100-1).
- FUTURE-AI. International consensus guideline for trustworthy and deployable AI in healthcare. DOI: [10.1136/bmj-2024-081554](https://doi.org/10.1136/bmj-2024-081554).

## License

MIT is the proposed license for original project code, subject to inclusion of the LICENSE file. It does not grant rights to MIMIC-IV data or third-party materials.

## Disclaimer

Research use only. This project is not a validated clinical decision support system and must not be used to guide patient care.
