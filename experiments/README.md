# Balanced PD classification pilot

This experiment compares seven model configurations on cross-sectional PD versus Control classification. It uses the same selected features as the earlier pilot and corrects genotype handling and input preprocessing. The saved run completed 20 evaluations across two settings, including three controls per setting. [Executed Kaggle notebook](balanced_pd_classification.ipynb) · [Aggregate results](aggregate_results.csv)

## Cohorts and shared splits

| Property | Earlier pilot | Balanced pilot |
|---|---:|---:|
| Participants | 582 | 378 |
| PD | 393 | 189 |
| Control | 189 | 189 |
| Class balancing | None | Sex-matched random undersampling |
| Missing variant dosage treatment | Zero | Training-set mode |
| Setting A features | 179 | 179 |
| Setting B features | 123 | 123 |

The notebook retains all 189 controls and samples one PD participant per control within recorded sex without replacement. Whole pairs stay together and are split stratified by recorded sex. Each split has identical sex counts across labels, and every model uses the same split.

| Partition | Total | Control | PD | Female pairs | Male pairs |
|---|---:|---:|---:|---:|---:|
| Train | 240 | 120 | 120 | 42 | 78 |
| Validation | 62 | 31 | 31 | 11 | 20 |
| Test | 76 | 38 | 38 | 13 | 25 |

Project 9001 inferred ancestry was audited across the matched cohort. It was excluded from matching to avoid conditioning on availability of a genetic record. Age and site were unavailable in the master CSV.

| Inferred ancestry | Control | PD |
|---|---:|---:|
| AFR | 9 | 3 |
| EAS | 0 | 2 |
| EUR | 175 | 171 |
| OTHER | 3 | 7 |
| Missing | 2 | 6 |

Both groups are predominantly EUR. The counts document remaining differences, and residual population stratification can affect the genetic results.

## Feature settings and preprocessing

| Group | Setting A | Setting B |
|---|---:|---:|
| RNA expression | 12 | 0 |
| PRS (six scores and five ancestry PCs) | 11 | 11 |
| Variant dosages | 72 | 72 |
| DaTSCAN SBR | 11 | 0 |
| FreeSurfer volumes | 16 | 16 |
| DTI (six substantia nigra ROIs per metric) | 24 | 24 |
| MDS-UPDRS III item ratings | 33 | 0 |
| **Total** | **179** | **123** |

Setting A uses all seven selected feature groups. Motor ratings capture signs used in clinical characterization, and dopaminergic imaging informed original PPMI cohort eligibility. Both create diagnostic circularity in this case-control task. Setting B excludes those identified diagnostic proxies and the 12 RNA features shortlisted from the same cohort. The appendix on integration provenance describes what is known about the shortlist. [PPMI original cohort methods](https://onlinelibrary.wiley.com/doi/10.1002/acn3.644) · [Integration provenance](../dataset/integration_provenance.md)

![Shared cohort, preprocessing and evaluation](images/arch_pipeline.png)

All primary models receive the same numerical values for a given setting. The training set supplies modes for missing variant dosages and medians for the other features. Standard scaling applies to the other features after median imputation. Observed dosages retain 0/1/2, and TransTab receives the original feature names. Mode imputation can attenuate rare-variant signals. The missingness-only control uses one pre-imputation binary indicator for each selected feature.

| Setting | Complete in full extract | Complete in train | Complete in validation | Complete in test |
|---|---:|---:|---:|---:|
| A | 74/582 | 26/240 | 10/62 | 8/76 |
| B | 160/582 | 62/240 | 18/62 | 18/76 |

In the matched cohort, all 24 selected DTI values are available for 51 controls and 55 PD participants. The experiment uses the same 76 test participants for both settings, including participants with incomplete inputs.

## Model configurations

The random seed is `42`. A probability strictly above `0.5` is classified as PD, with exact ties assigned to Control. No model uses explicit class weighting. The dummy selects Control in the balanced training tie.

| Model | Executed configuration |
|---|---|
| Logistic Regression | L2, `C=0.1`, `max_iter=2000` |
| Random Forest | `n_estimators=500`, `min_samples_leaf=3`, default `max_features='sqrt'` |
| XGBoost | `n_estimators=500`, `learning_rate=0.05`, `max_depth=5`, `subsample=0.8`, `colsample_bytree=0.8`, `eval_metric='logloss'` |
| LightGBM | `n_estimators=500`, `learning_rate=0.05`, `num_leaves=31`, `min_child_samples=10`, `subsample=0.8`, `colsample_bytree=0.8` |
| Most frequent (dummy) | `DummyClassifier(strategy='most_frequent')` |
| Missingness only (LogReg) | Logistic regression with `C=0.1`, `max_iter=2000`, and binary missingness inputs |

LightGBM leaves `subsample_freq` at its default of 0, so setting `subsample=0.8` does not activate row subsampling in this run. [LightGBM 4.6.0 classifier](https://lightgbm.readthedocs.io/en/v4.6.0/pythonapi/lightgbm.LGBMClassifier.html)

### TabPFN v2

![TabPFN v2 in-context classification](images/arch_tabpfn.png)

TabPFN v2 performs in-context classification with its downloaded pretrained checkpoint. The frozen model uses labeled training examples as context for test predictions. The run uses four estimators, `random_state=42`, and the default pretraining guards. Prior Labs lists support for up to 500 features for TabPFN v2, which covers both settings. [TabPFN model reference](https://docs.priorlabs.ai/models) · [TabPFN 2.0.9](https://pypi.org/project/tabpfn/2.0.9/)

### TransTab (Supervised)

![TransTab numerical encoding and binary classification](images/arch_transtab_supervised.png)

TransTab 0.0.5 tokenizes column names with the BERT tokenizer and averages the token embeddings using a padding mask. For a numerical field it scales the resulting column embedding by the field value, adds a learned bias, and projects it to the encoder space. All selected fields, including dosages, take this numerical path. The transformer contextualizes the sequence with a CLS token. A layer-normalized CLS embedding feeds a linear head that returns one logit. Training uses binary cross-entropy with logits, and inference applies a sigmoid. The tokenizer supplies vocabulary, while the experiment initializes and trains the tabular model locally. [TransTab paper](https://arxiv.org/abs/2205.09328) · [TransTab 0.0.5](https://pypi.org/project/transtab/0.0.5/)

The model uses width 128, three layers, eight attention heads and dropout 0.1. Training uses Adam, learning rate `1e-4`, batch size 64, validation AUC, patience 10 and a 50-epoch cap. Setting A reached its best validation AUC of 0.998 at epoch 17 (27 epochs run). Setting B reached 0.741 at epoch 13 (23 epochs run).

### TransTab Self-VPCL and random encoder control

![TransTab VPCL and random-initialized encoder comparison](images/arch_transtab_vpcl.png)

Both encoders use the same seeded initialization, width 128, two layers and eight heads. Self-VPCL trains for five epochs with Adam, learning rate `1e-4` and batch size 64, using three ordered overlapping column partitions (`num_partition=3`, `overlap_ratio=0.5`). The implementation uses a multi-view contrastive objective over temperature-scaled dot products of projected CLS representations. Other views of the same row are positives, and views from other rows supply negatives. The contrastive phase uses no diagnosis labels. After the encoder is frozen, a logistic head (`C=1.0`, `max_iter=300`) is trained on full-row CLS embeddings. The random-encoder control skips contrastive training and fits the same kind of logistic head. [TransTab paper](https://arxiv.org/abs/2205.09328) · [TransTab 0.0.5](https://pypi.org/project/transtab/0.0.5/)

## Results

The holdout contains 38 PD and 38 Control participants, so accuracy equals balanced accuracy. The AUC intervals are 95% percentile intervals based on 2,000 bootstrap resamples of whole test pairs within recorded sex. They are conditional on this cohort, split and fitted models. The comparisons are exploratory and unadjusted for multiplicity. [Aggregate metrics, including balanced accuracy, confusion counts and runtimes](aggregate_results.csv)

### Setting A · All seven selected feature groups

| Model | ROC-AUC | 95% AUC interval | Accuracy | PD F1 | Sensitivity | Specificity |
|---|---:|---:|---:|---:|---:|---:|
| Most frequent (dummy) | 0.500 | [0.500, 0.500] | 0.500 | 0.000 | 0.000 | 1.000 |
| Missingness only (LogReg) | 0.469 | [0.351, 0.588] | 0.487 | 0.506 | 0.526 | 0.447 |
| Logistic Regression | 0.999 | [0.996, 1.000] | 0.974 | 0.973 | 0.947 | 1.000 |
| Random Forest | 1.000 | [1.000, 1.000] | 1.000 | 1.000 | 1.000 | 1.000 |
| XGBoost | 1.000 | [1.000, 1.000] | 0.987 | 0.987 | 1.000 | 0.974 |
| LightGBM | 1.000 | [1.000, 1.000] | 0.987 | 0.987 | 1.000 | 0.974 |
| TabPFN v2 | 1.000 | [1.000, 1.000] | 0.987 | 0.987 | 1.000 | 0.974 |
| TransTab (Supervised) | 0.996 | [0.987, 1.000] | 0.947 | 0.944 | 0.895 | 1.000 |
| TransTab (Random + LogReg) | 0.989 | [0.972, 0.999] | 0.947 | 0.944 | 0.895 | 1.000 |
| TransTab (Self-VPCL + LogReg) | 0.988 | [0.970, 0.999] | 0.947 | 0.944 | 0.895 | 1.000 |

### Setting B · Genetics, structural MRI and DTI

| Model | ROC-AUC | 95% AUC interval | Accuracy | PD F1 | Sensitivity | Specificity |
|---|---:|---:|---:|---:|---:|---:|
| Most frequent (dummy) | 0.500 | [0.500, 0.500] | 0.500 | 0.000 | 0.000 | 1.000 |
| Missingness only (LogReg) | 0.470 | [0.359, 0.578] | 0.461 | 0.305 | 0.237 | 0.684 |
| Logistic Regression | 0.540 | [0.406, 0.657] | 0.526 | 0.538 | 0.553 | 0.500 |
| Random Forest | 0.578 | [0.443, 0.706] | 0.539 | 0.607 | 0.711 | 0.368 |
| XGBoost | 0.574 | [0.451, 0.690] | 0.579 | 0.628 | 0.711 | 0.447 |
| LightGBM | 0.631 | [0.514, 0.739] | 0.566 | 0.612 | 0.684 | 0.447 |
| TabPFN v2 | 0.614 | [0.480, 0.731] | 0.553 | 0.575 | 0.605 | 0.500 |
| TransTab (Supervised) | 0.641 | [0.514, 0.750] | 0.579 | 0.600 | 0.632 | 0.526 |
| TransTab (Random + LogReg) | 0.597 | [0.458, 0.711] | 0.566 | 0.602 | 0.658 | 0.474 |
| TransTab (Self-VPCL + LogReg) | 0.590 | [0.452, 0.704] | 0.566 | 0.612 | 0.684 | 0.447 |

![Holdout AUC with matched-pair bootstrap intervals](images/results_auc_comparison.png)

![Holdout ROC curves by feature setting](images/roc_curves.png)

### Paired AUC differences

The comparisons reuse the same bootstrap samples across models and settings. Deltas are taken from the saved notebook before rounding its displayed AUCs.

| Comparison | AUC difference | 95% interval |
|---|---:|---:|
| TabPFN v2 minus Logistic Regression (B) | +0.073 | [-0.063, +0.207] |
| Logistic regression minus missingness only (A) | +0.530 | [+0.412, +0.649] |
| Logistic regression minus missingness only (B) | +0.071 | [-0.101, +0.233] |
| Trained VPCL minus random encoder (A) | -0.001 | [-0.010, +0.007] |
| Trained VPCL minus random encoder (B) | -0.007 | [-0.027, +0.012] |
| A minus B — Logistic Regression | +0.459 | [+0.343, +0.592] |
| A minus B — Random Forest | +0.422 | [+0.294, +0.557] |
| A minus B — XGBoost | +0.426 | [+0.310, +0.549] |
| A minus B — LightGBM | +0.369 | [+0.261, +0.486] |
| A minus B — TabPFN v2 | +0.386 | [+0.269, +0.520] |
| A minus B — TransTab (Supervised) | +0.355 | [+0.248, +0.481] |
| A minus B — TransTab (Self-VPCL + LogReg) | +0.398 | [+0.288, +0.528] |

### Interpretation

- Setting A separates the sampled groups nearly perfectly with several models. It includes motor ratings and DaTSCAN measures that overlap with how the cohort was defined, and RNA features shortlisted from the same cohort. The A−B intervals show a difference after removing those three groups jointly. Their individual contributions cannot be isolated here.
- Setting B shows modest discrimination. LightGBM (0.631, 95% interval 0.514–0.739) and supervised TransTab (0.641, 0.514–0.750) have nominal intervals above 0.50. The small, previously explored holdout and multiple comparisons limit claims about generalizability and architectural superiority. Ancestry, raw MRI volumes and sparse DTI coverage also affect interpretation.
- The Setting B TabPFN–logistic regression and logistic regression–missingness-only differences are uncertain. The latter comparison concerns those two models. Both trained–random VPCL intervals include zero, so the run does not establish an improvement from five contrastive epochs or establish equivalence.
- The balanced cohort represents a 50% PD case-control sample. Threshold-based metrics depend on that sampling design. This experiment supports exploratory cross-sectional conclusions within the extract.

## Reproducing the run

1. Use a PPMI-permitted environment. The saved run used Kaggle, Python 3.13.16, a Tesla T4 GPU, and PyTorch `2.11.0+cu130`. Confirm that the environment and its data handling comply with the applicable PPMI terms before attaching any data. A private dataset setting alone does not establish authorization. [PPMI Data Use Agreement, Appendix A](https://www.ppmi-info.org/sites/default/files/docs/ppmi-data-use-agreement.pdf#page=3)
2. In that environment, make the authorized integrated file available as `baseline_multimodal_master.csv`, or set `CSV_OVERRIDE` in the notebook. The notebook checks the 582 × 878 shape and class counts. The reference file checksum is in the provenance notes. [Integration provenance](../dataset/integration_provenance.md)
3. Start a fresh Python session. On Kaggle the first cell resolves the packages with pip and reports actual versions. For a separately prepared environment, provision platform-appropriate PyTorch and the recorded versions, then set `INSTALL_PACKAGES=False`. The first run needs the BERT tokenizer and the official TabPFN v2 classifier checkpoint. Use approved download access or an existing cache, and set `TABPFN_CHECKPOINT` for a local checkpoint. The executed versions are listed in the requirements file and notebook output. [Recorded direct dependencies](../requirements.txt)
4. Run the notebook in order. Preprocessing is fitted on training rows only. Supervised TransTab uses validation for early stopping. Training time includes train embeddings and the logistic head for the VPCL configurations. Inference time covers the test probability pass, including test embeddings when applicable.

The saved `pip check` reported incompatibilities in unrelated Kaggle preinstalls, including `gradio`, `gradio-client`, and `diffusers` requiring newer `huggingface-hub`; it also reported issues for `bigframes`, `google-colab`, `dopamine-rl`, `moviepy`, and `ydf`. The experiment dependency checks passed with `huggingface-hub==0.36.2`, and all evaluations completed. The run also emitted a LightGBM feature-name warning and a PyTorch nested-tensor warning from TransTab. [Saved setup and execution output](balanced_pd_classification.ipynb)
