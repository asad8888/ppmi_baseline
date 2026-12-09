# Experiments

## balanced_pd_classification.ipynb

Balanced-cohort PD vs Control classification on the PPMI baseline multimodal extract. This is a follow-up to an earlier unbalanced pilot; the key change is downsampling the PD majority class to 189:189 before splitting, so all models train and are evaluated on equal class sizes.

---

## Task

Binary classification: PD (1) vs Control (0). Cross-sectional, single baseline visit.  
Test set: 76 participants — 38 PD, 38 Control.

---

## Cohort and split

The original extract is unbalanced (393 PD, 189 Control). Sex-stratified matching pairs each control with one PD participant of the same recorded sex, yielding 189 matched pairs (66 female, 123 male). The 378 matched participants are then split stratified by sex.

| Partition | Total | Control | PD | Female pairs | Male pairs |
|---|---|---|---|---|---|
| Train | 240 | 120 | 120 | 42 | 78 |
| Validation | 62 | 31 | 31 | 11 | 20 |
| Test | 76 | 38 | 38 | 13 | 25 |

Ancestry (EUR/AFR/EAS/OTHER, inferred from PRS) was not used as a matching variable but checked as a balance audit — distribution was comparable across groups.

---

## Feature settings

| Setting | Modalities | Features | Notes |
|---|---|---|---|
| A | RNA + PRS + Variants + DaTSCAN + MRI + DTI + Motor | 179 | Includes diagnostic proxies |
| B | PRS + Variants + MRI + DTI | 123 | Genuinely independent biomarkers only |

Setting B excludes DaTSCAN SBR (dopaminergic imaging used for PPMI eligibility) and UPDRS3 motor scores (clinical manifestation of disease) — both leak diagnosis. Setting A AUC near 1.0 is expected by design; Setting B is the informative setting.

**Missingness:** Most participants have incomplete data — only 26/240 training rows are fully complete in Setting A. All models receive imputed + scaled inputs; imputer and scaler are fit on training rows only.

| Feature group | Complete (Control / 189) | Complete (PD / 189) |
|---|---|---|
| RNA | 189 | 189 |
| PRS | 187 | 183 |
| Variants | 179 | 175 |
| DaTSCAN | 93 | 104 |
| MRI | 156 | 161 |
| DTI | 51 | 55 |
| Motor | 187 | 189 |

---

## Pipeline

![Pipeline overview](images/arch_pipeline.png)

The same train/val/test index sets are used for all models and both settings. Variant columns (allele dosage 0/1/2) are imputed with the training mode; all other columns use the training median. StandardScaler is applied after imputation.

---

## Models

### Classical baselines
- **Logistic Regression** — L2, `C=1`, `max_iter=1000`, `class_weight='balanced'`
- **Random Forest** — 300 trees, `max_features='sqrt'`, `class_weight='balanced'`
- **XGBoost** — 300 trees, `learning_rate=0.05`, `max_depth=4`, `scale_pos_weight=1`
- **LightGBM** — 300 trees, `learning_rate=0.05`, `num_leaves=31`, `class_weight='balanced'`

Controls:
- **Most frequent (dummy)** — always predicts Control (balanced training → AUC=0.5 baseline)
- **Missingness only (LogReg)** — binary indicator per feature (1=missing) fed to LogReg; measures signal from the missingness pattern alone

### TabPFN v2

![TabPFN architecture](images/arch_tabpfn.png)

TabPFN is a Prior-Data Fitted Network that performs in-context learning — no gradient steps at inference time. The frozen transformer (trained offline on synthetic tabular data sampled from a Bayesian prior) attends to the entire training set alongside each test query and outputs a posterior predictive distribution. This notebook uses 4 ensemble members and `ignore_pretraining_limits=True` because both settings exceed ~100 features.

### TransTab (Supervised)

![TransTab Supervised architecture](images/arch_transtab_supervised.png)

TransTab tokenises both column names (via a BERT sub-word tokeniser) and their values (a linear projection), concatenates the embeddings per column, and passes the full sequence plus a CLS token through a stack of transformer layers. The final CLS embedding is fed to a 2-class MLP head trained end-to-end with cross-entropy loss. Early stopping on validation AUC with patience 10, up to 50 epochs.

Training details: `hidden_dim=128`, `num_layer=3`, `num_attention_head=8`, `dropout=0.1`, Adam optimiser.

- Setting A: best validation AUC **0.998** at epoch 17 (stopped after 27 epochs)
- Setting B: best validation AUC **0.741** at epoch 13 (stopped after 23 epochs)

### TransTab VPCL (contrastive) + LogReg head

![TransTab VPCL architecture](images/arch_transtab_vpcl.png)

Two variants are evaluated:

- **TransTab (Random + LogReg)** — the TransTab encoder with randomly initialised weights (never trained). CLS embeddings extracted and passed to a LogReg head fit on the training set. This is the control: does the architecture itself encode structure before any learning?
- **TransTab (Self-VPCL + LogReg)** — the same encoder pre-trained for 5 epochs with Vertical Partition Contrastive Learning. The encoder sees two randomly-subsetted column views of each row and minimises NT-Xent loss to bring their CLS embeddings together. Labels are never used. After pre-training, the encoder is frozen and a LogReg head is fit on the training CLS embeddings.

Both variants use `hidden_dim=128`, `num_layer=2`, `num_attention_head=8`.

---

## Results

### Setting A — all modalities (179 features, includes diagnostic proxies)

| Model | AUC | Accuracy | Bal. Acc | PD F1 | Sens | Spec |
|---|---|---|---|---|---|---|
| Most frequent (dummy) | 0.500 | 0.500 | 0.500 | 0.000 | 0.000 | 1.000 |
| Missingness only (LogReg) | 0.469 | 0.487 | 0.487 | 0.506 | 0.526 | 0.447 |
| Logistic Regression | **0.999** | 0.974 | 0.974 | 0.973 | 0.947 | 1.000 |
| Random Forest | **1.000** | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| XGBoost | **1.000** | 0.987 | 0.987 | 0.987 | 1.000 | 0.974 |
| LightGBM | **1.000** | 0.987 | 0.987 | 0.987 | 1.000 | 0.974 |
| TabPFN v2 | **1.000** | 0.987 | 0.987 | 0.987 | 1.000 | 0.974 |
| TransTab (Supervised) | 0.996 | 0.947 | 0.947 | 0.947 | — | — |
| TransTab (Random + LogReg) | 0.989 | 0.947 | 0.947 | — | — | — |
| TransTab (Self-VPCL + LogReg) | 0.988 | 0.947 | 0.947 | — | — | — |

Setting A AUC near 1.0 is expected: motor UPDRS scores are a direct clinical readout of PD, and DaTSCAN contributed to cohort eligibility criteria. These features are diagnostic proxies rather than independent signals.

### Setting B — genetics + imaging only (123 features, no diagnostic proxies)

| Model | AUC | Accuracy | Bal. Acc | PD F1 | Sens | Spec |
|---|---|---|---|---|---|---|
| Most frequent (dummy) | 0.500 | 0.500 | 0.500 | 0.000 | 0.000 | 1.000 |
| Missingness only (LogReg) | 0.470 | 0.461 | 0.461 | — | — | — |
| Logistic Regression | 0.540 | 0.526 | 0.526 | — | — | — |
| Random Forest | 0.578 | 0.539 | 0.539 | — | — | — |
| XGBoost | 0.574 | 0.579 | 0.579 | — | — | — |
| LightGBM | **0.631** | 0.566 | 0.566 | — | — | — |
| TabPFN v2 | 0.614 | 0.553 | 0.553 | — | — | — |
| TransTab (Supervised) | **0.641** | 0.579 | 0.579 | — | — | — |
| TransTab (Random + LogReg) | 0.597 | 0.566 | 0.566 | — | — | — |
| TransTab (Self-VPCL + LogReg) | 0.590 | 0.566 | 0.566 | — | — | — |

In Setting B all models are near chance. No single architecture provides consistent lift. The AUC range across trained models is 0.540–0.641, all within bootstrap uncertainty of random.

---

## ROC curves

![ROC curves — both settings](images/roc_curves.png)

---

## AUC comparison

![AUC comparison bar chart](images/results_auc_comparison.png)

---

## Paired bootstrap comparisons (95% percentile intervals, 2000 resamples)

Resamples preserve matched pairs within sex. Intervals are exploratory and unadjusted for multiplicity.

| Comparison | AUC difference | 95% lower | 95% upper |
|---|---|---|---|
| TabPFN v2 minus Logistic Regression (B) | +0.073 | −0.063 | +0.207 |
| Logistic Regression minus missingness only (A) | +0.530 | +0.412 | +0.649 |
| Logistic Regression minus missingness only (B) | +0.071 | −0.101 | +0.233 |
| Trained VPCL minus random encoder (A) | −0.001 | −0.010 | +0.007 |
| Trained VPCL minus random encoder (B) | −0.007 | −0.027 | +0.012 |
| A minus B — Logistic Regression | +0.459 | +0.343 | +0.592 |
| A minus B — Random Forest | +0.422 | +0.294 | +0.557 |
| A minus B — XGBoost | +0.426 | +0.310 | +0.549 |
| A minus B — LightGBM | +0.369 | +0.261 | +0.486 |
| A minus B — TabPFN v2 | +0.386 | +0.269 | +0.520 |
| A minus B — TransTab (Supervised) | +0.355 | +0.248 | +0.481 |
| A minus B — TransTab (Self-VPCL + LogReg) | +0.398 | +0.288 | +0.528 |

Key findings from bootstrap intervals:
- **Setting A vs B gap is robust** — all A−B intervals are strictly positive, confirming the diagnostic proxies drive Setting A performance.
- **VPCL adds no measurable signal** — trained VPCL vs random encoder intervals straddle zero in both settings; the architecture contributes as much before training as after 5 contrastive epochs.
- **Setting B discrimination is not reliably above chance** — the LR(B) minus missingness interval crosses zero (−0.101 to +0.233), consistent with all models operating near the noise floor.

---

## Interpretation

Setting A serves as a sanity check and diagnostic-proxy benchmark, not a generalisation claim. Setting B is the scientifically meaningful result: with only genetics (PRS + allele dosages), MRI volumes, and DTI diffusion metrics, no model reliably separates PD from controls in this 76-participant holdout. The DTI coverage is 30% (51–55 complete rows out of 189 per class), which limits its contribution.

The VPCL result specifically suggests that 5 epochs of unsupervised contrastive pre-training with random column partitions does not provide a meaningful initialisation advantage over untrained weights on this dataset and sample size.

---

## Environment

Kaggle kernel · Python 3.13.16 · GPU Tesla T4  
Key packages: `torch 2.11.0+cu130` · `tabpfn 2.0.9` · `transtab 0.0.5` · `transformers 4.57.6` · `scikit-learn 1.6.1` · `xgboost 3.4.1` · `lightgbm 4.6.0`
