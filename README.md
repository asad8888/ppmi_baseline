# PPMI baseline multimodal PD classification

An exploratory study of cross-sectional Parkinson’s disease (PD) versus Control classification. The custom integrated extract has 582 participants (393 PD and 189 Control) and 878 columns. Approved researchers can request the underlying source data through PPMI. The integrated CSV is a project artifact kept outside this repository. [PPMI data access](https://www.ppmi-info.org/access-data-specimens/download-data)

## Dataset and selected features

Coverage refers to the 582-participant extract. The table covers the feature groups relevant to the two classification settings.

| Feature group | Available features | Used in Setting A | Dataset coverage |
|---|---:|---:|---:|
| RNA expression | 12 | 12 | 100% |
| PRS scores, PCs and dosages | 106 | 11 | 98.1% |
| Genetic variants | 72 | 72 | 97.6%* |
| DaTSCAN SBR | 33 | 11 | 50.3% |
| FreeSurfer segmentation statistics | 64 | 16 | 84.2% |
| FreeSurfer surface area | 70 | 0 | 84.2% |
| FreeSurfer cortical thickness | 70 | 0 | 84.2% |
| DTI | 32 | 24 | 29.9% |
| MDS-UPDRS III unspecified ratings and total | 34 | 33 | 99.8%* |
| **Selected features** | | **179** | |

\* Variant coverage counts participants with at least one observed dosage. MDS-UPDRS coverage counts participants with an assessment record, including records with incomplete scores.

The dataset documentation covers the full schema, linkage rules, known provenance gaps and aggregate figures. [Dataset overview](dataset/baseline_dataset_overview.md) · [878-column dictionary](dataset/column_dictionary.csv) · [Integration provenance](dataset/integration_provenance.md)

## Balanced pilot

The follow-up uses sex-matched random undersampling to construct a balanced cohort of 189 PD and 189 Control participants. Both settings use the same participants and splits.

- **Setting A** uses all seven selected feature groups, including DaTSCAN, motor ratings and shortlisted RNA.
- **Setting B** uses four selected feature groups (PRS, variants, structural MRI and DTI). It excludes the identified diagnostic proxies and shortlisted RNA.

The experiments folder documents the earlier pilot, the executed follow-up, model configurations, uncertainty and reproduction steps. [Experiments and results](experiments/README.md) · [Executed notebook](experiments/balanced_pd_classification.ipynb) · [Aggregate metrics](experiments/aggregate_results.csv)

## Data use

Keep participant-level inputs, outputs and trained model artifacts in environments permitted by the applicable PPMI terms. Any future software license must apply only to original project code. PPMI controls access to and redistribution of study data and participant-derived records. [PPMI Data Use Agreement](https://www.ppmi-info.org/sites/default/files/docs/ppmi-data-use-agreement.pdf) · [PPMI guidance and publication policy](https://www.ppmi-info.org/access-data-specimens/guidance-resources)
