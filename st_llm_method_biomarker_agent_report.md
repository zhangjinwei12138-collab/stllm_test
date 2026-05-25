# ST LLM Pearson Benchmark and Biomarker Agent Report

Generated from existing workflow outputs on 2026-05-22. Values are Pearson r summaries; for method-level tables, the reported mean is the mean of per-slide gene-level Pearson means unless noted.

## 1. Data Sources and Scope

- **STimage Breast** uses the notebook paths from `/proj/daiweilab/shared/jinwei/Benchmark_plot_adaptive_cluster.ipynb`, including `Gemini3_spot` (`10_Gemini3flash_tile20_spot_scale_AllInput_NoAnno`) as the spot-scale mask LLM run.

- **HEST CCRCC** uses `/proj/daiweilab/users/jinweizh/LLM_Results/K10_SelectedTissues_Experiments_v3/CCRCC/_summary/ccrcc_llm_vs_kpmptrained_histogene_his2st_summary.csv`.

- **KPMP diseased ST** uses `/proj/daiweilab/users/jinweizh/LLM_Results/KPMP_DISEASED_ST_Experiments_v3/_summary/kpmp_methods_common_slides_overall_summary.csv`.

- **Breast biomarker agent feedback** uses `/proj/daiweilab/users/jinweizh/LLM_Results/BREAST_filter_Biomarker7_Experiments/_summary/breast_biomarker7_agent_feedback_summary.csv`. This rerun currently has 38/40 complete slides for the agent prior condition.

- **CCRCC classic12 biomarkers** are not in the original CCRCC 100-gene panel, so His2ST/HistoGene KPMP-trained outputs cannot be compared for those 12 genes without rerunning those methods or using a count/gene panel containing them.


## 2. Overall Method Comparison

| dataset          | method           |   n_slides |   mean_of_slide_means |   median_of_slide_means |   std_of_slide_means | median_genes   | note                                                                              |
|:-----------------|:-----------------|-----------:|----------------------:|------------------------:|---------------------:|:---------------|:----------------------------------------------------------------------------------|
| STimage Breast   | LLM              |         40 |                0.0985 |                  0.0561 |               0.1527 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | LLM_Gemini3      |         40 |                0.1172 |                  0.0885 |               0.1613 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | Gemini3_spot     |         40 |                0.1098 |                  0.1063 |               0.163  | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | Gemini3_run_10   |         40 |                0.1196 |                  0.0992 |               0.1662 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | gemini3_edit_5   |         40 |                0.1254 |                  0.1374 |               0.1495 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | adaptive_cluster |         40 |                0.1389 |                  0.1178 |               0.1545 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | His2ST           |         40 |                0.0155 |                  0.0154 |               0.0304 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | HistoGene        |         40 |                0.0383 |                  0.0353 |               0.0348 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | STFlow           |         40 |                0.2058 |                  0.176  |               0.1375 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| STimage Breast   | STRank           |         40 |                0.0889 |                  0.0777 |               0.0399 | 98.0000        | common genes across all listed methods; includes Gemini3_spot spot-scale mask run |
| HEST CCRCC       | LLM              |         24 |                0.0926 |                  0.1028 |               0.0666 | 100.0000       | 24 INT slides; LLM vs KPMP-trained His2ST/HistoGene; 100-gene panel               |
| HEST CCRCC       | His2ST           |         24 |                0.0351 |                  0.0329 |               0.0425 | 100.0000       | 24 INT slides; LLM vs KPMP-trained His2ST/HistoGene; 100-gene panel               |
| HEST CCRCC       | HistoGene        |         24 |                0.0194 |                  0.0087 |               0.0314 | 100.0000       | 24 INT slides; LLM vs KPMP-trained His2ST/HistoGene; 100-gene panel               |
| KPMP diseased ST | LLM              |        138 |                0.0531 |                  0.0563 |               0.0903 |                | 138 common KPMP slides; 100-gene KPMP panel                                       |
| KPMP diseased ST | His2ST           |        138 |                0.0564 |                  0.0478 |               0.0628 |                | 138 common KPMP slides; 100-gene KPMP panel                                       |
| KPMP diseased ST | HistoGene        |        138 |                0.143  |                  0.1442 |               0.0888 |                | 138 common KPMP slides; 100-gene KPMP panel                                       |

**Readout:** On STimage Breast, `Gemini3_spot` is the original spot-scale mask run. On KPMP, HistoGene is clearly strongest by mean slide Pearson. On HEST CCRCC, LLM is strongest among the three available methods.


## 3. STimage Breast: Detailed Method Table

Common-method aggregation used 40 slides and 36140 gene-method observations after intersecting genes across all Breast methods.

| method           |   n_slides |   mean_of_slide_means |   median_of_slide_means |   std_of_slide_means |   median_common_genes |
|:-----------------|-----------:|----------------------:|------------------------:|---------------------:|----------------------:|
| LLM              |         40 |                0.0985 |                  0.0561 |               0.1527 |                    98 |
| LLM_Gemini3      |         40 |                0.1172 |                  0.0885 |               0.1613 |                    98 |
| Gemini3_spot     |         40 |                0.1098 |                  0.1063 |               0.163  |                    98 |
| Gemini3_run_10   |         40 |                0.1196 |                  0.0992 |               0.1662 |                    98 |
| gemini3_edit_5   |         40 |                0.1254 |                  0.1374 |               0.1495 |                    98 |
| adaptive_cluster |         40 |                0.1389 |                  0.1178 |               0.1545 |                    98 |
| His2ST           |         40 |                0.0155 |                  0.0154 |               0.0304 |                    98 |
| HistoGene        |         40 |                0.0383 |                  0.0353 |               0.0348 |                    98 |
| STFlow           |         40 |                0.2058 |                  0.176  |               0.1375 |                    98 |
| STRank           |         40 |                0.0889 |                  0.0777 |               0.0399 |                    98 |

## 4. Breast Biomarker Genes: Original LLM vs Other Methods vs Agent Feedback

Genes: ERBB2, MIEN1, MUC1, KRT19, SCGB2A2, MUCL1, TFF3. `old_nonadaptive_LLM_mean` is the non-adaptive original LLM result used for biomarker comparison; `agent_feedback_mean` is the rerun with prior feedback plus Google Search.

| gene    |   n_slides |   stflow_mean |   his2st_mean |   old_nonadaptive_LLM_mean |   adaptive_cluster_mean |   gemini3_edit_5_mean |   agent_n |   agent_feedback_mean |   LLM_minus_stflow |   rerun_minus_old_nonadaptive |   rerun_minus_stflow |
|:--------|-----------:|--------------:|--------------:|---------------------------:|------------------------:|----------------------:|----------:|----------------------:|-------------------:|------------------------------:|---------------------:|
| ERBB2   |         40 |        0.2338 |        0.0043 |                     0.2437 |                  0.2424 |                0.254  |        38 |                0.2273 |             0.0099 |                       -0.0164 |              -0.0065 |
| KRT19   |         40 |        0.271  |       -0.0309 |                     0.2013 |                  0.254  |                0.2106 |        38 |                0.2083 |            -0.0697 |                        0.007  |              -0.0627 |
| MIEN1   |         40 |        0.1378 |       -0.0096 |                     0.1877 |                  0.193  |                0.1731 |        38 |                0.139  |             0.0499 |                       -0.0487 |               0.0012 |
| MUC1    |         40 |        0.1409 |        0.0041 |                     0.1807 |                  0.199  |                0.1615 |        38 |                0.1554 |             0.0397 |                       -0.0253 |               0.0144 |
| MUCL1   |         35 |        0.1049 |        0.0117 |                     0.1122 |                  0.0958 |                0.0762 |        33 |                0.0746 |             0.0073 |                       -0.0375 |              -0.0302 |
| SCGB2A2 |         33 |        0.095  |        0.014  |                     0.1518 |                  0.1378 |                0.1225 |        32 |                0.1185 |             0.0569 |                       -0.0334 |               0.0235 |
| TFF3    |         39 |        0.1031 |        0.0198 |                     0.0843 |                  0.1017 |                0.0786 |        37 |                0.0986 |            -0.0188 |                        0.0142 |              -0.0045 |

**Readout:** The original non-adaptive LLM is better than STFlow on ERBB2/MIEN1/MUC1/SCGB2A2/MUCL1 and worse on KRT19/TFF3. The current agent feedback rerun does not improve overall versus the old non-adaptive LLM; it improves KRT19 and TFF3 but drops ERBB2, MIEN1, MUC1, SCGB2A2, and MUCL1.


## 5. HEST CCRCC: Overall 100-Gene Comparison

| method    |   n_slides |   mean_of_slide_means |   median_of_slide_means |   std_of_slide_means |   median_n_genes |
|:----------|-----------:|----------------------:|------------------------:|---------------------:|-----------------:|
| LLM       |         24 |                0.0926 |                  0.1028 |               0.0666 |              100 |
| His2ST    |         24 |                0.0351 |                  0.0329 |               0.0425 |              100 |
| HistoGene |         24 |                0.0194 |                  0.0087 |               0.0314 |              100 |

**Readout:** For the existing CCRCC 100-gene HEST comparison, LLM has the highest mean slide Pearson among LLM, His2ST, and HistoGene.


## 6. HEST CCRCC Biomarker Availability

Classic12 genes: CA9, PAX8, PAX2, AQP1, KRT7, EPCAM, VIM, CD70, HAVCR1, CXCR4, VCAM1, CAV1. Overlap with original CCRCC 100-gene panel: 0/12. Classic12 LLM no-prior runs produced parsed Q3 predictions but failed at `tile_analysis.py`; completed Pearson CSVs: 0/24.

| gene   | in_original_CCRCC_100_panel   | available_in_KPMPtrained_His2ST_HistoGene_outputs   | classic12_LLM_no_prior_corr_available   |
|:-------|:------------------------------|:----------------------------------------------------|:----------------------------------------|
| CA9    | False                         | False                                               | False                                   |
| PAX8   | False                         | False                                               | False                                   |
| PAX2   | False                         | False                                               | False                                   |
| AQP1   | False                         | False                                               | False                                   |
| KRT7   | False                         | False                                               | False                                   |
| EPCAM  | False                         | False                                               | False                                   |
| VIM    | False                         | False                                               | False                                   |
| CD70   | False                         | False                                               | False                                   |
| HAVCR1 | False                         | False                                               | False                                   |
| CXCR4  | False                         | False                                               | False                                   |
| VCAM1  | False                         | False                                               | False                                   |
| CAV1   | False                         | False                                               | False                                   |

**Readout:** A fair classic12 biomarker comparison against His2ST/HistoGene is not available from the current workflow outputs, because those methods were run on the original CCRCC 100-gene panel and the classic12 genes have zero overlap with that panel.


## 7. HEST CCRCC Existing Kidney/CCRCC-Related Genes in the 100-Gene Panel

The two genes previously discussed that do exist in the CCRCC 100-gene panel are FXYD2 and ATP1B1. The table below compares original LLM, available agent-fold prior outputs, His2ST, and HistoGene.

| gene   | method                             |   n_slides |   mean_r |   median_r |   pos_frac |
|:-------|:-----------------------------------|-----------:|---------:|-----------:|-----------:|
| ATP1B1 | LLM_baseline_100gene               |         24 |   0.3109 |     0.3512 |     0.8333 |
| ATP1B1 | LLM_agent_fold_gated_prior_100gene |          8 |   0.2297 |     0.2253 |     0.75   |
| ATP1B1 | His2ST_KPMPtrain                   |         24 |  -0.0388 |    -0.035  |     0.4583 |
| ATP1B1 | HistoGene_KPMPtrain                |         24 |  -0.008  |     0.0009 |     0.5    |
| FXYD2  | LLM_baseline_100gene               |         24 |   0.1385 |     0.0964 |     0.7917 |
| FXYD2  | LLM_agent_fold_gated_prior_100gene |          8 |   0.126  |     0.1794 |     0.625  |
| FXYD2  | His2ST_KPMPtrain                   |         24 |  -0.0598 |    -0.0515 |     0.25   |
| FXYD2  | HistoGene_KPMPtrain                |         24 |  -0.0387 |    -0.013  |     0.375  |

## 8. Agent Feedback Results Already Available

### Breast biomarker7 agent rerun

| gene    |   old_nonadaptive_r_mean |   rerun_prior_r_n |   rerun_prior_r_mean |   rerun_minus_old_nonadaptive |   rerun_minus_stflow |
|:--------|-------------------------:|------------------:|---------------------:|------------------------------:|---------------------:|
| ERBB2   |                   0.2437 |                38 |               0.2273 |                       -0.0164 |              -0.0065 |
| MIEN1   |                   0.1877 |                38 |               0.139  |                       -0.0487 |               0.0012 |
| MUC1    |                   0.1807 |                38 |               0.1554 |                       -0.0253 |               0.0144 |
| KRT19   |                   0.2013 |                38 |               0.2083 |                        0.007  |              -0.0627 |
| SCGB2A2 |                   0.1518 |                32 |               0.1185 |                       -0.0334 |               0.0235 |
| MUCL1   |                   0.1122 |                33 |               0.0746 |                       -0.0375 |              -0.0302 |
| TFF3    |                   0.0843 |                37 |               0.0986 |                        0.0142 |              -0.0045 |

### CCRCC fold-gated prior rerun, same 8 slides as available agent outputs

| method                             |   n_slides |   mean_of_slide_means |   median_of_slide_means |   std_of_slide_means |
|:-----------------------------------|-----------:|----------------------:|------------------------:|---------------------:|
| LLM_baseline_same8_100gene         |          8 |                0.1316 |                  0.1182 |               0.0452 |
| LLM_agent_fold_gated_prior_100gene |          8 |                0.0624 |                  0.0502 |               0.0735 |

**Readout:** Breast biomarker agent feedback is mixed and overall lower than old non-adaptive LLM. CCRCC fold-gated prior, on the 8 slides currently available, is also lower than the same-slide baseline mean.


## 9. Generated Supporting Tables

- `/proj/daiweilab/users/jinweizh/LLM_Results/_reports/report_overall_method_comparison.csv`

- `/proj/daiweilab/users/jinweizh/LLM_Results/_reports/report_stimage_breast_methods_overall.csv`

- `/proj/daiweilab/users/jinweizh/LLM_Results/_reports/report_breast_biomarker_agent_comparison.csv`

- `/proj/daiweilab/users/jinweizh/LLM_Results/_reports/report_ccrcc_classic12_availability.csv`

- `/proj/daiweilab/users/jinweizh/LLM_Results/_reports/report_ccrcc_fxyD2_atp1b1_method_comparison.csv`

- `/proj/daiweilab/users/jinweizh/LLM_Results/_reports/report_ccrcc_agent_same8_overall.csv`
