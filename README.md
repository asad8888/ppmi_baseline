# PPMI Baseline Multimodal — PD Classification

Cross-sectional PD vs Control classification using the PPMI baseline multimodal dataset. The dataset is not included in this repository; it is available to approved researchers through the [PPMI data access portal](https://www.ppmi-info.org/access-data-specimens/download-data).

## Repository structure

```
ppmi/
├── dataset/        Structural description of the baseline multimodal CSV
└── experiments/    Model training notebooks and results
```

## Dataset

582 PPMI participants at baseline (393 PD, 189 Control). Seven modalities:

| Modality | Features | Coverage |
|---|---|---|
| RNA expression | 12 shortlisted genes | ~100% |
| Polygenic risk scores | 106 (scores, PCs, per-SNP) | ~100% |
| Genetic variants | 72 SNPs (allele dosage 0/1/2) | ~100% |
| DaTSCAN SBR ratios | 11 regional ratios | 50% |
| FreeSurfer 7 MRI volumes | 64 regional volumes | 84% |
| DTI substantia nigra ROIs | 24 diffusion metrics | 30% |
| UPDRS3 motor scores | 33 items | ~100% |

The `dataset/` folder contains a full structural study of the CSV (column groups, dtypes, missingness, value ranges) with accompanying visualisations.

## Experiments

`experiments/balanced_pd_classification.ipynb` — balanced-cohort PD vs Control classification. Downsamples the majority class to 189:189 to remove class imbalance before evaluating XGBoost, LightGBM, Random Forest, Logistic Regression, TransTab (supervised + VPCL contrastive), and TabPFN across two feature settings:

- **Setting A** — all seven modalities (includes DaTSCAN and motor scores as diagnostic proxies)
- **Setting B** — genetics and imaging only (PRS, variants, MRI volumes, DTI; no diagnostic proxies)

Notebooks were run on Kaggle (Python 3.13, GPU T4).
