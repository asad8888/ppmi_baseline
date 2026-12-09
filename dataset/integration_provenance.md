# Integration provenance

This document describes what can be verified about the custom `baseline_multimodal_master.csv` used in this repository. PPMI distributes its source tables through its access portal. The integrated file is a project artifact. [PPMI data access](https://www.ppmi-info.org/access-data-specimens/download-data) · [PPMI guidance and data dictionary](https://www.ppmi-info.org/access-data-specimens/guidance-resources)

## Snapshot identification

| Item | Evidence |
|---|---|
| Integrated extract | 582 participants × 878 columns, 393 `PD` and 189 `Control` |
| Upstream snapshot | The reviewed PPMI source filenames for DaTSCAN, MRI, DTI and the data dictionary carry the date 12 November 2026. The download timestamps and the dates of every contributing source are unavailable. |
| Integration date and version | The internal integration overview is dated 6 December 2026. The exact build timestamp, integration code revision and release identifier are unverified. |
| Version of this artifact | SHA-256 `52914d4dcb6c881476411ab9ad57f9557489891bdcca6db0e4734a0f02f6fe18` |
| Integration materials | The internal overview references upstream integration code and source-mapping reports. Those materials are absent from this checkout, so the checks below describe observed alignment and distinguish it from algorithm provenance. |

PPMI updates source data over time. Record the source filenames and download dates for any future reconstruction. A current download can differ from the snapshot used here. [PPMI Data User Guide](https://www.ppmi-info.org/access-data-specimens/guidance-resources)

## Participant and temporal alignment

| Block | Verified alignment | Remaining provenance limits |
|---|---|---|
| RNA and labels | `PATNO` and RNA sample ID are unique. Every RNA visit is coded `BL` and marked QC `pass`. RNA sample IDs carry IR3 prefixes. `rna_group` contains the two source labels retained in the export. | The source table, field and transformation used to populate `rna_group` are unverified. The internal overview confirms the 12 genes were shortlisted from the same cohort. It does not establish whether selection used labels from all 582 participants or how the exported expression was normalized. |
| Genetic consensus, variants and PRS | Genetics fields are linked at the participant level in the integrated table. All 571 populated Project 9001 event codes are `SC`. | The variant calls' source snapshot and handling of missing calls are unverified. A missing dosage is distinct from an observed zero. |
| Clinical assessments | The integrated extract retains the assessment dates and record identifiers in their source blocks. Part III is populated in the unspecified block, while the medication-ON and medication-OFF blocks are empty. | The Part I, Part III and ADL blocks omit a source `EVENT_ID`. The exact visit filters and duplicate-resolution rules could not be established from the available records. |
| DaTSCAN | All populated `dat_*_SOURCE_EVENT_ID` fields are `SC`, with the explicit rule `screening_to_baseline`. | The export does not reconstruct the logic for choosing among multiple eligible screening records. |
| MRI visits and acquisition | All 579 retained MRI visit records match upstream `BL` records by participant and record ID. The 540 acquisition rows carry `exact_scan_month_to_mri_clinical_visit`. All 540 scan months match a source `BL` MRI visit month for the same participant, and 537 match the MRI visit month retained on the integrated row. | The selection rule for the three differing retained visit months is unverified. |
| MRIQC and FreeSurfer | All 491 MRIQC rows and all 490 rows in each of the three FreeSurfer blocks match upstream `BL` values by participant. | The checked source matches establish the visit code. They do not establish that every measure can be assigned to an identical day or scan session. |
| DTI | The source table stores `PATNO`, scan month (`INFODT`) and the measurement type. The 174 exported participants match the source by participant and values across FA and all three eigenvalues. All 174 source months equal the retained MRI acquisition month. | The source DTI table lacks `EVENT_ID` and the export drops the DTI month. The cross-check supports month-level alignment. The original join and tie-breaking code is unavailable. |

The RNA baseline anchor, screening scan eligibility, and month-level imaging matches should be considered when interpreting the data as cross-sectional. [PPMI original cohort methods](https://onlinelibrary.wiley.com/doi/10.1002/acn3.644)
