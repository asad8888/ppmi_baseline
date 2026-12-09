# Study of `baseline_multimodal_master.csv`

This file describes the [PPMI baseline multimodal CSV](baseline_multimodal_master.csv), a participant-level extract anchored on one QC-passing baseline RNA sample per participant. Some linked records come from screening. The counts describe this extract. [Baseline multimodal overview](14_Baseline_Multimodal_Overview.pdf)

| Measure | Value |
|---|---:|
| Rows / distinct `PATNO` values | 582 / 582 |
| Columns | 878 |
| `rna_group` = `PD` | 393 (67.5%) |
| `rna_group` = `Control` | 189 (32.5%) |
| Missing cells | 163,884 / 510,996 (32.07%) |
| Fully populated / partially populated / entirely empty columns | 71 / 626 / 181 |

The CSV stores `rna_group` as text. The classification notebook derives a binary `label` with PD = 1 and Control = 0. All `rna_visit` values are `BL`. The 582 RNA sample IDs are unique. There are 255 male and 138 female participants in the PD group, and 123 male and 66 female participants in the Control group. [Final classification notebook](02_final_PD_Classification.ipynb)

## 1. Column inventory

Each column belongs to one of the 31 groups below. Types are inferred by pandas 2.2.3 with default `read_csv` settings. The file contains 775 `float64`, 67 `object`, 32 `int64`, and 4 `bool` columns. Inferred types can reflect storage and missingness. For example, many score and dosage columns load as floats even though their observed values are integers. The missing-cell rate for each group is the number of blank cells divided by the total number of cells in that group (582 rows × its column count). The source codes `X` and `-` are counted as populated cells.

| Group | Column selector | Columns | Inferred types | Missing cells | Empty columns |
|---|---|---:|---|---:|---:|
| Participant / RNA sample metadata | `PATNO`, RNA sample ID, visit, group, sex | 5 | 4 object, 1 int64 | 0.00% | 0 |
| RNA QC and sequencing metrics | Other `rna_*` | 9 | 5 float64, 3 int64, 1 object | 0.00% | 0 |
| RNA expression | `<gene> RNA level (normalized)` | 12 | 12 float64 | 0.00% | 0 |
| Genetic consensus fields | `genetic_*` | 20 | 15 object, 5 int64 | 4.95% | 0 |
| Genetic variant dosages | `variant_*` | 72 | 72 float64 | 2.47% | 0 |
| PRS score models | `prs9001_Genetic_PRS_PRS*` | 6 | 6 float64 | 1.89% | 0 |
| PRS ancestry PCs | `prs9001_Genetic_PRS_PC1`–`PC10` | 10 | 10 float64 | 1.89% | 0 |
| PRS allele dosages | `prs9001_rs*` | 90 | 90 float64 | 1.89% | 0 |
| PRS record metadata | `prs9001_Genetic_PRS_InfPop`, `prs9001_EVENT_ID` | 2 | 2 object | 1.89% | 0 |
| PRS input coverage fields | `prs_input_*` | 3 | 3 float64 | 19.76% | 0 |
| MDS-UPDRS Part I items and total | `updrs1_NP1*` | 7 | 7 float64 | 0.17% | 0 |
| MDS-UPDRS Part I metadata | Other `updrs1_*` | 6 | 4 object, 2 float64 | 0.17% | 0 |
| MDS-UPDRS Part III unspecified items and total | `updrs3_unspecified_NP3*` | 34 | 34 float64 | 0.19% | 0 |
| MDS-UPDRS Part III unspecified other fields | Other `updrs3_unspecified_*` | 29 | 23 float64, 6 object | 60.95% | 16 |
| MDS-UPDRS Part III OFF block | `updrs3_off_*` | 63 | 63 float64 | 100.00% | 63 |
| MDS-UPDRS Part III ON block | `updrs3_on_*` | 63 | 63 float64 | 100.00% | 63 |
| MDS-UPDRS Part IV block | `updrs4_*` | 21 | 21 float64 | 100.00% | 21 |
| Modified Schwab and England ADL | `se_adl_*` | 6 | 4 object, 2 float64 | 32.30% | 0 |
| MRIQC metrics | `mriqc_*` | 56 | 56 float64 | 15.64% | 0 |
| MRI acquisition metadata | `mri_acq_*` | 9 | 5 float64, 4 object | 58.67% | 4 |
| MRI visit fields | `mri_visit_*` | 11 | 7 float64, 4 object | 26.23% | 2 |
| FreeSurfer segmentation statistics | `fs7_vol_*` | 64 | 64 float64 | 15.81% | 0 |
| FreeSurfer cortical surface area | `fs7_sa_*` | 70 | 70 float64 | 15.81% | 0 |
| FreeSurfer cortical thickness | `fs7_cth_*` | 70 | 70 float64 | 15.81% | 0 |
| DaTSCAN acquisition metadata | `dat_acq_*` | 12 | 7 object, 5 float64 | 39.18% | 4 |
| DaTSCAN visit fields | `dat_visit_*` | 17 | 11 float64, 6 object | 41.63% | 5 |
| DaTSCAN visual interpretation and metadata | `dat_visual_*` | 6 | 4 object, 2 float64 | 23.97% | 1 |
| DaTSCAN quantitative SBRs | `dat_sbr_*_REF_CWM` | 33 | 33 float64 | 49.66% | 0 |
| DaTSCAN SBR metadata | Other `dat_sbr_*` | 9 | 6 object, 3 float64 | 60.84% | 2 |
| DTI values | `dti_*` | 32 | 32 float64 | 70.10% | 0 |
| Availability flags | `has_*` | 31 | 23 int64, 4 bool, 4 float64 | 9.05% | 0 |
| **Total** | | **878** | | **32.07%** | **181** |

The 181 entirely empty columns are 63 Part III OFF, 63 Part III ON, 16 Part III unspecified other fields, 21 Part IV, 12 DaTSCAN metadata, and 6 MRI acquisition or visit fields. The `has_*` flags are counted separately.

## 2. Participant coverage

Each percentage uses the number of participants in its column as the denominator. Availability for a record can coexist with missing fields within that record.

| Measure or record | Coverage definition | All (582) | PD (393) | Control (189) |
|---|---|---:|---:|---:|
| RNA expression | All 12 values present | 582 (100.0%) | 393 (100.0%) | 189 (100.0%) |
| PRS scores | `has_prs_scores` | 571 (98.1%) | 384 (97.7%) | 187 (98.9%) |
| Genetic variants | At least one dosage present, `has_genetic_variants` | 568 (97.6%) | 381 (96.9%) | 187 (98.9%) |
| Part I rater-completed assessment | `has_updrs1` | 581 (99.8%) | 393 (100.0%) | 188 (99.5%) |
| Part III unspecified motor assessment | `has_updrs3_unspecified` | 581 (99.8%) | 393 (100.0%) | 188 (99.5%) |
| Modified Schwab and England ADL | `has_se_adl` | 394 (67.7%) | 393 (100.0%) | 1 (0.5%) |
| MRI visit | `has_mri_visit` | 579 (99.5%) | 391 (99.5%) | 188 (99.5%) |
| MRI acquisition | `has_mri_acq` | 540 (92.8%) | 365 (92.9%) | 175 (92.6%) |
| MRIQC | `has_mriqc` | 491 (84.4%) | 334 (85.0%) | 157 (83.1%) |
| FreeSurfer 7 | All 204 fields present | 490 (84.2%) | 334 (85.0%) | 156 (82.5%) |
| MRI measure | `has_mri_measure` | 493 (84.7%) | 335 (85.2%) | 158 (83.6%) |
| DaTSCAN visit | `has_dat_visit` | 536 (92.1%) | 364 (92.6%) | 172 (91.0%) |
| DaTSCAN acquisition | `has_dat_acq` | 531 (91.2%) | 373 (94.9%) | 158 (83.6%) |
| DaTSCAN visual interpretation | `has_dat_visual` | 531 (91.2%) | 373 (94.9%) | 158 (83.6%) |
| DaTSCAN quantitative SBR | All 33 ratios present, `has_dat_sbr` | 293 (50.3%) | 200 (50.9%) | 93 (49.2%) |
| DTI | All 32 values present, `has_dti` | 174 (29.9%) | 123 (31.3%) | 51 (27.0%) |
| Core modalities | `has_core_modalities` | 449 (77.1%) | 318 (80.9%) | 131 (69.3%) |
| Core modalities and PRS | `has_core_modalities_and_prs` | 441 (75.8%) | 312 (79.4%) | 129 (68.3%) |

`has_core_modalities` is the intersection of `has_motor_assessment`, `has_mri_measure`, and `has_dat_scan_result`. In this file, `has_dat_scan_result` is true when SBR or visual data are available, for 531 participants. The illustrative quantitative subset in the overview requires a Part III total, left and right FreeSurfer putamen volumes, and left and right putamen SBRs. It has 246 participants (170 PD, 76 Control). [Baseline multimodal overview](14_Baseline_Multimodal_Overview.pdf)

DTI coverage is 174, and 79 participants have both DTI and quantitative SBRs. Requiring RNA expression, PRS scores, at least one variant dosage, Part I and Part III records, FreeSurfer, MRIQC, SBRs, and DTI yields 77 participants (62 PD, 15 Control). Requiring RNA, PRS scores, and any variant dosage yields 566. Requiring all 72 variant dosages in that last combination yields 540.

Availability varies by label in this extract. For example, DTI is present for 31.3% of PD and 27.0% of Control participants, and DaTSCAN visual interpretation is present for 94.9% and 83.6%, respectively. These counts describe observed coverage. The reasons for unavailability and the missing-data mechanism remain undetermined.

## 3. Modality details

### RNA sample, QC, and expression

All 13 `rna_*` fields are populated, and every `rna_qc_flag` is `pass`.

| Field | Observed values |
|---|---|
| `rna_rin` | 1.0–10.0 |
| `rna_mapping_rate` | 20.42–92.55% |
| `rna_library_size` | 5,211,089–66,224,495 |
| `rna_batch` | 29 codes, 1–28 and 201 |
| `rna_mrna_percent` | 10.5808–70.402% |
| `rna_total_reads` | 51,081,082–256,803,085 |
| `rna_detected_features` | 24,744–55,327 |
| `rna_zero_fraction` | 0.05874–0.57904 |

The 12 normalized expression columns cover BMX, PRRG4, TMCC3, NFE4, AC007298.2, LSMEM1, RNU1-2, CISD2, LINC01806, USP12, RNF11, and RAP1GAP. The integration overview documents that these genes were shortlisted from the same baseline cohort. The specific normalization method for the exported values is unverified. Selection on this cohort can inflate apparent performance in a holdout drawn from the same cohort if the shortlist used holdout labels. [Baseline multimodal overview](14_Baseline_Multimodal_Overview.pdf)

### Genetics and polygenic risk scores

- The 20 `genetic_*` fields are from the genetics consensus record and include assay availability codes, APOE genotype, gene-specific findings, and notes. All 582 participants have that record. Variant and PRS completeness are measured separately. [PPMI Data User Guide, §10.2](../Quick_Start/PPMI_Data_User_Guide_20260806.pdf#page=39)
- The 72 `variant_*` columns carry observed dosages of 0, 1, or 2. The names specify the genomic position, reference and alternate alleles, the counted allele, a gene or locus annotation, and an rsID. Some include a functional annotation. The counted allele matches the alternate allele in 54 headers and the reference allele in 18, so read the named allele when interpreting the dosage. Of the 72 columns, 53 contain at least one value of 2. For `variant_chr1:155235843:T:C_C_GBA_N370S_rs76763715`, 557 rows have 0, nine have 1, one has 2, and 15 are blank. Across the block, 568 participants have at least one observed dosage and 542 have all 72. A blank conveys no observed dosage in this export.
- The 108 Project 9001 columns comprise six PRS scores, ten ancestry principal components, 90 named-allele dosages, and two record metadata fields. The 571 covered participants have all 108 values, with `prs9001_EVENT_ID` = `SC`. The allele-dosage fields store 0, 1, or 2, and 86 of 90 contain a 2. The source describes distinct SNP sets for the different scores. Exact SNP sets and score weights for these six fields require the Project 9001 methods documentation. [PPMI Data User Guide, §10.2](../Quick_Start/PPMI_Data_User_Guide_20260806.pdf#page=41)
- The three `prs_input_*` fields are separate from the 108 Project 9001 columns. They record input rows, distinct loci, and nonmissing genotypes. All three are 240 for 467 participants and blank for 115. This pattern matches `has_genotype_coverage` and differs from PRS score availability.

All score names in the table below start with `prs9001_Genetic_PRS_`. SD is the sample standard deviation of the 571 observed values for each score.

| Score suffix | Mean | SD | Missing rows |
|---|---:|---:|---:|
| `PRS88` | −0.455 | 0.630 | 11 |
| `PRS83` | 0.050 | 1.032 | 11 |
| `PRSp90` | −0.449 | 0.633 | 11 |
| `PRSp88` | −0.103 | 0.949 | 11 |
| `PRSp87` | −0.357 | 0.618 | 11 |
| `PRSp85` | 0.062 | 1.029 | 11 |

### DaTSCAN

The five `dat_*` blocks contain 77 fields in total. The 33 numeric `dat_sbr_*_REF_CWM` columns are specific binding ratios for 11 target regions with combined, left, and right values, using cerebral white matter as the reference. The other nine `dat_sbr_*` fields are metadata. Each populated `dat_*_SOURCE_EVENT_ID` is `SC`, and each populated `dat_*_MATCH_RULE` is `screening_to_baseline`. [PPMI DaTSCAN quantitative analysis methods](../send/PPMI_DaTSCAN_SPECT_Quantitative_Analysis_Methods_v1.0_20250902.pdf)

Selected SBR distributions, each with 293 observations:

| Region within `dat_sbr_*_REF_CWM` | Mean | SD | Range |
|---|---:|---:|---:|
| `STRIATUM` | 1.009 | 0.370 | 0.36–2.15 |
| `CAUDATE` | 1.006 | 0.346 | 0.16–2.17 |
| `PUTAMEN` | 0.994 | 0.461 | 0.30–2.25 |
| `CAUDATE_L` | 1.007 | 0.372 | 0.18–2.18 |
| `CAUDATE_R` | 1.005 | 0.358 | 0.13–2.16 |
| `PUTAMEN_L` | 0.989 | 0.479 | 0.27–2.24 |
| `PUTAMEN_R` | 1.001 | 0.479 | 0.31–2.32 |
| `PRECOMMISSURAL_PUTAMEN_L` | 1.311 | 0.516 | 0.37–2.73 |
| `PRECOMMISSURAL_PUTAMEN_R` | 1.306 | 0.520 | 0.41–2.96 |
| `POSCOMMISSURAL_PUTAMEN_L` | 0.752 | 0.468 | 0.08–1.97 |
| `POSCOMMISSURAL_PUTAMEN_R` | 0.735 | 0.462 | 0.08–1.92 |

Dopaminergic imaging contributed to eligibility for the original PPMI early-PD cohort, alongside clinical criteria. The protocol used DAT imaging or, at the Australian site, VMAT2 imaging. In this export, visual interpretations are positive for 372 of 373 covered PD participants and 3 of 158 covered controls. Imaging-derived predictors in this cohort can therefore capture information used in cohort assignment. [PPMI original cohort methods](https://onlinelibrary.wiley.com/doi/10.1002/acn3.644)

### MRI and DTI

- **FreeSurfer 7.** The same 490 participants have all 204 FreeSurfer fields. The 64 `fs7_vol_*` fields include regional and global volumes in mm³, volume-to-intracranial-volume ratios, and surface-hole counts. The 70 `fs7_sa_*` fields contain 34 Desikan–Killiany parcel areas and one `WhiteSurfArea` summary per hemisphere, in mm². The 70 `fs7_cth_*` fields contain 34 parcel thicknesses and one `MeanThickness` summary per hemisphere, in mm. [Desikan–Killiany atlas methods](https://surfer.nmr.mgh.harvard.edu/pub/articles/desikan06-parcellation.pdf#page=3)
- **MRIQC and source records.** MRIQC supplies 56 technical image-quality metrics, including CJV, CNR, EFC, FBER, FWHM, and tissue-specific summary statistics. All 56 are present for 491 participants, with 15.64% of metric cells missing overall. The nine `mri_acq_*` and 11 `mri_visit_*` fields are separate source records. The 22.26% missing rate applies to the combined 76 MRIQC, acquisition, and visit fields.
- **DTI.** Each metric (`FA`, `E1`, `E2`, and `E3`) has eight fields: six substantia nigra ROIs (`SN_ROI1` to `SN_ROI6`) and two cerebral peduncle reference regions (`SN_REF1` and `SN_REF2`). FA is fractional anisotropy. E1, E2, and E3 are the three diffusion tensor eigenvalues, with E1 representing axial diffusivity. The same 174 participants have all 32 values. The six substantia nigra FA column means range from 0.304 to 0.331. [PPMI DTI ROI methods](../Imaging/PPMI_DTI_ROI_Methods_20160915.pdf)

### Clinical assessments

- **MDS-UPDRS Part I, non-motor experiences of daily living.** The 13 fields include six rater-completed item ratings on a 0–4 scale, their `NP1RTOT` subtotal, and six metadata fields. All 13 are present for 581 participants. The observed subtotal ranges from 0 to 13. [MDS-UPDRS overview](https://mds.movementdisorders.org/updrs/about.php), [PPMI annotated data dictionary](../Data___Databases/Data_Dictionary_-__Annotated__12Nov2026.csv)
- **MDS-UPDRS Part III, motor examination.** There are 189 fields across three 63-column blocks for unspecified, OFF, and ON medication-state records. The unspecified block has 33 item ratings on a 0–4 scale, `NP3TOT`, and 29 other fields, including Hoehn and Yahr stage and exam metadata. Thirty items have 581 observations and three have 580. There are 580 complete rows for the 34 score fields. The total has a mean of 14.64, sample SD of 11.87, and range of 0–51. The mean is 21.03 for PD (393 observations) and 1.22 for Control (187 observations). The OFF and ON blocks are entirely blank in this extract. PPMI’s published original-cohort protocol describes timed OFF and ON assessments after dopaminergic treatment starts. [MDS-UPDRS scale](https://mds.movementdisorders.org/UserFiles/New%20UPDRS%207%203%2008%20final.pdf#page=18), [PPMI longitudinal assessment methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC6001458/)
- **MDS-UPDRS Part IV, motor complications.** All 21 fields are blank. The block contains 16 `NP4*` fields, including ratings, time calculations and a total, plus five metadata fields. Part IV covers dyskinesia, motor fluctuations, and related complications. [MDS-UPDRS scale](https://mds.movementdisorders.org/UserFiles/New%20UPDRS%207%203%2008%20final.pdf#page=28)
- **Modified Schwab and England Activities of Daily Living.** The six `se_adl_*` fields contain `MSEADLG` and five record fields. The observed score ranges from 70 to 100, with 394 records. [PPMI annotated data dictionary](../Data___Databases/Data_Dictionary_-__Annotated__12Nov2026.csv)

### Availability flags

There are 31 `has_*` fields. Four are boolean (genetic consensus, PRS scores, genetic variants, and genotype coverage), 23 are integer 0/1 flags, and four per-metric DTI flags are 1 when present and blank otherwise. Each per-metric DTI flag has 174 ones and 408 blanks. The overall `has_dti` flag is populated for every row and uses 0 for unavailable. `has_updrs3_off`, `has_updrs3_on`, and `has_updrs4` are 0 throughout.

## 4. Relationship to the classification notebook

The feature-selection cell in the final notebook produces the following counts when applied to this CSV. A complete row here means all selected input fields are present before imputation. [Final classification notebook](02_final_PD_Classification.ipynb)

| Setting | Selected fields | Features | Complete rows before imputation |
|---|---|---:|---:|
| A | 12 RNA, 11 PRS (six scores and five PCs), 72 variants, 11 SBRs, 16 FreeSurfer volumes, 24 DTI, 33 motor ratings | 179 | 74 (59 PD, 15 Control) |
| B | 11 PRS, 72 variants, 16 FreeSurfer volumes, 24 DTI | 123 | 160 (113 PD, 47 Control) |

The notebook uses all 582 rows with imputation. It fills missing variant dosages with 0 and casts the observed values to integers, preserving values of 2 at that step. Zero-filling is a notebook assumption. The CSV has distinct blanks and observed zeros. Setting A includes Part III ratings, which directly capture motor signs that contribute to cohort definition, and DaTSCAN SBRs, which reflect imaging related to eligibility. Its results measure discrimination within this cohort. [Final classification notebook](02_final_PD_Classification.ipynb), [PPMI original cohort methods](https://onlinelibrary.wiley.com/doi/10.1002/acn3.644)

## 5. Figures

- Selected RNA, SBR, motor total, MRI volume, DTI FA, and PRS distributions. ![Figure 3](images/fig3_key_distributions.png)
- Motor item means and PD/Control counts for selected imaging subsets. ![Figure 5](images/fig5_updrs_cohort.png)
- Selected FreeSurfer volume distributions and DTI metrics for the six substantia nigra ROIs. ![Figure 6](images/fig6_mri_dti.png)

Figures 1 and 2 use older group labels, including a 76-field MRI QC grouping that contains acquisition and visit metadata. Figure 1 also labels PRS allele dosages as weights and counts the DTI reference regions among the ROIs. Use the inventory and coverage tables above for MRIQC and the other audited counts. Figure 4 labels carrier frequency with minor allele frequency thresholds. Carrier proportion and allele frequency use different denominators.

![Figure 1](images/fig1_modality_coverage.png)
![Figure 2](images/fig2_dtype_missing.png)
![Figure 4](images/fig4_variants_missing.png)
