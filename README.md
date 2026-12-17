# Multimodal Analysis of Breast Cancer: Transcriptomics, Histopathology and Their Integration

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25314989.svg)](https://doi.org/10.5281/zenodo.25314989)

Thesis repository for the integrated study of TCGA-BRCA bulk RNA-seq profiles and whole-slide histopathology images, fused with MOFA+, including external validation on the INC Bogotá cohort.

This repository also accompanies the article *"Histopathology and Transcriptomics for Intrinsic Subtype Classification in Women with Breast Cancer: A Multimodal Benchmark with External Validation in a Colombian Cohort"* (submitted to the *International Journal of Molecular Sciences*). See [Thesis vs. article](#thesis-vs-article) for the differences between the two.

> **Author:** Daniela Laguna-Santofimio · **Supervisors:** Liliana López-Kleine, Fabio A. González · **Institution:** Universidad Nacional de Colombia · **Year:** 2026

## Abstract

Breast cancer (BC) is characterized by high biological heterogeneity, resulting from genetic and environmental interactions that remodel the tumor microenvironment and complicate its clinical characterization. BC is the most common neoplasm and one of the leading causes of death among women worldwide. In 2022, 2.3 million cases were diagnosed and more than 665,000 deaths were recorded; in Colombia, these figures reached 17,018 cases and 4,752 deaths, with projections of sustained growth through 2045. This scenario poses a critical challenge for healthcare systems, exacerbated by the limited availability of specialists and diagnostic delays. Given the limitations of conventional diagnostic methods, this project proposes the development of machine learning models capable of integrating histopathological images and transcriptomic data to classify patients according to their subtype. BC has been classified using various histological, immunohistochemical, and molecular criteria; however, in this study, we focus on the classification of intrinsic molecular subtypes. Using machine learning approaches, this project aims to compare unimodal and multimodal models that may help elucidate key clinical variants relevant to classification. This work seeks to evaluate the effectiveness of integrating omics data and diagnostic images for breast cancer classification, thereby advancing toward more timely, accurate, and equitable diagnoses and contributing to the development of personalized medicine based on integrative methodologies supported by artificial intelligence.

## Study design

The project asks whether the molecular subtype of a breast tumour (Luminal A, Luminal B, Basal-like) can be predicted from tissue morphology, from gene expression, and from the two combined, on a paired TCGA-BRCA cohort of **552 patients** with both a whole-slide image and an RNA-seq profile.

It is organised in three phases:

| Phase | Module | Question |
|---|---|---|
| 1 | `01_Transcriptomic_branch` | How well does gene expression alone recover the subtype? |
| 2 | `02_Histopathological_branch` | How much subtype signal is there in the slide image, and which patch representation extracts the most? |
| 3 | `03_Multimodal_branch` | Do the two modalities share structure, and does fusing them with MOFA+ improve on either alone? |

A single **patient-level train/test partition (386 / 166)** is drawn once in Phase 1 (`01_Transcriptomic_branch/Consensus_DEG_signature.ipynb`) and reused verbatim by Phases 2 and 3. This is what makes the modalities comparable and the fusion legitimate: the same patients are in the training set everywhere, so no image model is ever tested on a patient whose expression profile trained the transcriptomic model. Every phase also uses the same evaluation protocol — hyperparameter tuning by 5-fold stratified CV, a held-out test set, and a final 5 × 3 repeated stratified CV with a paired Wilcoxon test between the two best models.

## Repository structure

```
brca-multimodal/
├── README.md
├── .gitignore
├── LICENSE
├── envs/                                   # Python environments, one per modality
│   ├── requirements_rna.txt
│   ├── requirements_wsi.txt
│   └── requirements_mofa.txt
├── 00_Data/
│   └── GDC_TOOLS_TCGA_BRCA.ipynb           # GDC download commands and manifest handling
├── 01_Transcriptomic_branch/               # Phase 1 - RNA-seq
│   ├── Transcriptomica_QC-filtered.ipynb   # QC and filtering: 19,964 -> 17,324 genes
│   ├── Consensus_DEG_signature.ipynb       # 604-gene signature; ORIGIN OF THE SPLIT
│   └── DEG_limma/                          # differential expression in R
│       ├── limma_one_vs_others.R
│       ├── limma_one_vs_one.R
│       └── interseccion_OvO_OvR.R
├── 02_Histopathological_branch/            # Phase 2 - Whole-slide images (see its README)
│   ├── README.md
│   ├── 00_common_preprocessing/            # in-house preprocessing, approaches E1-E4
│   │   ├── wsi_step1_segmentation.py
│   │   └── wsi_step2_patch_extraction.py
│   ├── E1_kimianet_mosaico/                # E1: mosaics of 16 k-medoids patches
│   │   ├── 01_mosaic_building.ipynb
│   │   ├── 02_feature_extraction.ipynb
│   │   ├── 03_experimental_design.ipynb
│   │   └── E1_KimiaNet-Mosaic.ipynb
│   ├── E2_E3_crops/                        # E2-E3: 224x224 crops (KimiaNet / UNI)
│   │   ├── E2_KimiaNet-Crop.ipynb
│   │   └── E3_UNI-Crop.ipynb
│   ├── E4_kimianet_kmedoids/               # E4: k-medoids on KimiaNet embeddings
│   │   └── E4_KimiaNet-KMedoids.ipynb
│   └── E5_uni2h_kmedoids/                  # E5: UNI2-h, independent tiling
│       ├── E5_UNI2h-KMedoids.ipynb
│       └── E5_wsi_processing/              # preprocessing package (see its README)
│           ├── README.md
│           ├── run_wsi_pipeline.py         # single CLI driver: slides in, HDF5 + QC out
│           └── wsi_processing/
├── 03_Multimodal_branch/                   # Phase 3 - MOFA+ integration
│   ├── MOFA_UNI-Parches-Crop.ipynb         # thesis version: similarity, Mantel, MOFA+, classification, INC
│   └── MOFA_UNI-Parches-Crop_article.ipynb # article version (centered similarity/Mantel, single-view CV)
├── supplementary/
│   └── Supplementary_Material.pdf          # Tables S1-S14, Figures S1-S12 of the article
└── thesis/
    └── Anexos.pdf                          # Annexes A-F of the thesis (Spanish)
```

**Where each section of the article lives.**

| Article section | Location in this repository |
|---|---|
| 2.1 Cohorts and data | `00_Data/GDC_TOOLS_TCGA_BRCA.ipynb` |
| 2.2 Transcriptomic analysis | `01_Transcriptomic_branch/` (QC in `Transcriptomica_QC-filtered.ipynb`; limma scripts in `DEG_limma/`; 604-gene signature in `Consensus_DEG_signature.ipynb`) |
| 2.3 Histopathological analysis | `02_Histopathological_branch/` (one folder per approach E1–E5) |
| 2.4 Multimodal integration | `03_Multimodal_branch/MOFA_UNI-Parches-Crop_article.ipynb` (steps 1–8) |
| 2.5 Classification protocol | No separate folder: each branch runs the same protocol on its own representation |
| 2.6 External validation (INC) | Inside each branch, see the table below |

**External validation on the INC Bogotá cohort (article Table 5 and Figure 3).** Each branch validates its own
models on the INC cohort, in the notebook that trains them:

| Branch (Table 5 column) | Notebook | Section |
|---|---|---|
| Transcriptomic (604-gene signature) | `01_Transcriptomic_branch/Consensus_DEG_signature.ipynb` | 4. External validation: INC Bogotá cohort |
| Transcriptomic (full transcriptome, Supplementary Table S1) | `01_Transcriptomic_branch/Transcriptomica_QC-filtered.ipynb` | 5. External validation on the INC Bogotá cohort |
| Histopathological (E3 UNI-Crop) | `02_Histopathological_branch/E2_E3_crops/E3_UNI-Crop.ipynb` | 6. External validation — INC Bogotá cohort |
| Multimodal (MOFA+) | `03_Multimodal_branch/MOFA_UNI-Parches-Crop_article.ipynb` | Step 9 (projection of the INC patients, Eq. 2 of the article) |

E1 (`E1_KimiaNet-Mosaic.ipynb`, section 4) also contains an exploratory INC validation; its results are not reported in the thesis or in the article.

## Phase 3 — Multimodal integration with MOFA+

### Rationale

Before fusing anything, the two modalities are tested for shared structure. Patient–patient similarity matrices are built for each one (Pearson correlation over the 604-gene signature for RNA; cosine similarity over the L2-normalised embeddings for WSI) and compared with a **Mantel test** with 9,999 permutations. Only if the two geometries agree above chance does a joint latent space make sense.

**MOFA+** (Multi-Omics Factor Analysis) is then fitted on both views at once. It decomposes the two matrices into a small set of latent factors shared by all patients, and reports, for every factor, how much variance it explains **in each view separately**. That decomposition is what distinguishes a factor driven by gene expression, one driven by morphology, and one genuinely shared by both — which is the question the whole thesis turns on.

### Pipeline

| Step | Content |
|---|---|
| 1 | Loading and preprocessing. RNA (already log2-transformed) centred per gene; WSI embeddings L2-normalised per patient, then centred per feature. Gaussian likelihood for both views. |
| 2 | Patient–patient similarity matrices, intra- vs inter-subtype gap with Mann-Whitney U, heatmaps ordered by subtype. |
| 3 | Mantel test, global and per subtype. |
| 3b | Single-view MOFA models (RNA-only, WSI-only) as the unimodal baseline. |
| 4 | MOFA+ training (K = 15 initial factors, ARD prior prunes them, spike-and-slab sparsity on the weights) and extraction of factor scores `Z`, weights `W` and R² per factor and view. |
| 5 | Association between factors and PAM50 subtype: one-way ANOVA per factor with Benjamini–Hochberg FDR correction. |
| 6 | GSEA on the RNA weights (MSigDB Hallmark, KEGG, GO-BP) for biological interpretation. |
| 7 | Supervised classification on the factor scores, under the same protocol as Phases 1 and 2. |
| 8 | Visualisations: variance heatmap, factor scatter and violins, UMAP, orthogonality, top genes per factor. |
| 9 | External validation: the INC patients are projected onto the trained factor space and classified. |
| 10 | Unimodal vs multimodal comparison. |

The notebook is parameterised by the WSI extractor: `WSI_EXTRACTOR_NAME`, `WSI_FEAT_DIM` and `WSI_PATH` select which Phase 2 representation feeds the fusion, so the same notebook can be re-run for any of the five approaches. The results below correspond to **UNI-Parches-Crop** (Approach 3, 1024-D).

The MOFA model is cached as `mofa_model.hdf5` and reused if it exists; delete it to retrain.

## Reproducing the analysis

1. **Environments.** Create one virtual environment per modality from `envs/`. They are not interchangeable: the RNA environment requires **scikit-learn < 1.8** (the logistic-regression grid uses `multi_class`, removed in 1.8), while the WSI environment requires **NumPy >= 2** (OpenCV 4.13). The MOFA environment adds `mofapy2` (0.7.4), `gseapy` (1.2.1), `statsmodels` and `h5py` on top of the RNA one.
2. **Data.** Download the TCGA-BRCA files with the commands in `00_Data/GDC_TOOLS_TCGA_BRCA.ipynb`. The INC RNA-seq data are available in GEO under accession [GSE280902](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280902); the INC slides require institutional approval. Data files are excluded from version control (see `.gitignore`).
3. **Execution order.** `01_Transcriptomic_branch` → `02_Histopathological_branch` → `03_Multimodal_branch`. The order is a hard dependency, not a convention: Phase 1 writes the train/test partition, and Phase 3 consumes both the 604-gene signature and the WSI feature table produced in Phase 2.
4. **Outputs.** Notebooks write to `resultados/`, with a module-specific file prefix to prevent collisions.

## Reference results

Obtained with seed 42. Minor numerical differences may occur across platforms and library versions.

### Phase 1 — Transcriptomics (604-gene consensus signature, test set n = 166)

| Model | Test F1-macro |
|---|---|
| Logistic regression | 0.94 |
| SVM | 0.92 |
| XGBoost | 0.91 |
| Random forest | 0.90 |
| KNN | 0.88 |

### Phase 2 — Histopathology (repeated CV, F1-macro)

| Approach | Best model | F1-macro |
|---|---|---|
| E3 — UNI crops | Logistic regression | 0.741 ± 0.034 |
| E5 — UNI2-h k-medoids | SVM | 0.733 ± 0.041 |
| E1 — KimiaNet mosaics (Euclidean) | SVM | 0.659 ± 0.051 |
| E2 — KimiaNet crops | Logistic regression | 0.460 ± 0.033 |
| E4 — KimiaNet k-medoids | Logistic regression | 0.451 ± 0.049 |

Morphology alone therefore carries real but much weaker subtype signal than expression, and the feature extractor matters more than the classifier: the two foundation models (UNI, UNI2-h) reach 0.73-0.74 while every KimiaNet representation stays below 0.66.

### Phase 3 — Shared structure

Mantel test, RNA vs WSI distance matrices (n = 552, 152,076 pairs): **r = 0.174, p = 1.0 × 10⁻⁴** (9,999 permutations). The association is significant but explains only about 3.0 % of the variance. Per subtype, all three significant at p = 1.0 × 10⁻⁴: LumA r = 0.131, Basal r = 0.100, LumB r = 0.062.

The two modalities are therefore weakly but genuinely coupled, and the coupling is of the same small order in every subtype.

> **Note on centering.** Both similarity matrices are built on centered inputs: Pearson centers by construction, and the WSI embeddings are L2-normalised and then centered per feature, the same preprocessing MOFA+ applies to that view. An earlier version computed the cosine similarity on uncentered embeddings, which left the component shared by all patients in every pair; that version gave r = 0.112 (1.2 % of the variance), a global subtype gap of 0.0287 instead of 0.0477, and a per-subtype ordering in which Basal-like led and Luminal B was not significant. That ordering was an artefact of the shared component.

### Phase 3 — MOFA+ factor space (UNI-Parches, 14 factors after ARD pruning)

Total variance explained: **RNA 43.3 %, WSI 46.3 %**. The decomposition per factor shows near-complete separation rather than fusion: F1 is RNA-driven (R² 32.9 % RNA vs 2.3 % WSI), while F2 and F3 are WSI-driven (7.8 % and 6.8 % WSI vs about 0.02 % RNA). Factors significantly associated with subtype after FDR correction include F1 (p ≈ 3 × 10⁻³¹⁰), F4 and F2.

### Phase 3 — Classification on the factor scores (test set n = 166)

| Model | CV F1-macro | Test F1-macro | Test accuracy |
|---|---|---|---|
| Logistic regression | 0.883 ± 0.026 | **0.907** | 0.904 |
| SVM | 0.878 ± 0.027 | 0.895 | 0.892 |
| XGBoost | 0.867 ± 0.019 | 0.854 | 0.849 |
| Random forest | 0.881 ± 0.026 | 0.849 | 0.843 |
| KNN | 0.830 ± 0.033 | 0.784 | 0.777 |

Paired Wilcoxon, logistic regression vs random forest (per-fold F1-macro): p = 0.975. K-means (k = 3) on the factor scores: ARI = 0.576.

### Phase 3 — Unimodal vs multimodal

On the held-out test set (n = 166):

| Latent space | Best model | Test F1-macro |
|---|---|---|
| MOFA multimodal | Logistic regression | 0.907 |
| MOFA RNA-only | Random forest | 0.896 |
| MOFA WSI-only | Logistic regression | 0.446 |

On that single partition the fusion appears to add about one point of F1 over expression alone. **Repeated
5 × 3 cross-validation on the full cohort reverses the comparison**, and does so for every classifier:

| Model | MOFA RNA-only | MOFA multimodal | Difference |
|---|---|---|---|
| SVM | 0.917 ± 0.025 | 0.878 ± 0.027 | +0.039 |
| Logistic regression | 0.914 ± 0.022 | 0.883 ± 0.026 | +0.031 |
| Random forest | 0.908 ± 0.022 | 0.881 ± 0.026 | +0.027 |
| XGBoost | 0.905 ± 0.026 | 0.867 ± 0.019 | +0.038 |
| KNN | 0.876 ± 0.028 | 0.830 ± 0.033 | +0.046 |

The RNA-only latent space wins in all five, by 0.027 to 0.046. The test-set margin rests on 166 patients;
the cross-validated difference is consistent across every classifier. The honest reading is therefore that
**adding the histopathological view does not improve the latent space and most likely degrades it**: the
image view takes up latent capacity that the transcriptomic view uses more effectively. Both MOFA models
were fitted on the complete cohort before partitioning, so all these values are inflated to a similar
extent; the comparison between them holds, their absolute magnitude does not.

### Phase 3 — External validation (INC Bogotá, n = 23, all Luminal B)

The INC patients are projected onto the trained factor space and classified. Sensitivity for Luminal B:

| Model | Correct | Sensitivity | Predicted distribution |
|---|---|---|---|
| SVM | 23 / 23 | 1.000 | all LumB |
| KNN | 21 / 23 | 0.913 | 21 LumB, 2 Basal |
| Random forest | 15 / 23 | 0.652 | 15 LumB, 5 LumA, 3 Basal |
| XGBoost | 7 / 23 | 0.304 | 13 LumA, 7 LumB, 3 Basal |
| Logistic regression | 0 / 23 | 0.000 | 22 LumA, 1 Basal |

The spread from 0.000 to 1.000 across models that perform almost identically on TCGA is the central caveat of this section (see below).

## Limitations

1. **The external validation does not rank the models.** On the INC cohort the best TCGA model (logistic regression) assigns none of the 23 cases correctly, while SVM assigns all of them. With a single class present, a model biased towards Luminal B scores 1.000 without having learnt anything transferable. These numbers measure robustness to domain shift, not clinical accuracy, and no model should be selected on them.
2. **Nine signature genes are missing from the INC panel** and are imputed with a constant, including genes with large MOFA weights on F1 (LY6D, C6orf15, FGFBP1). Since F1 is the factor that carries the subtype signal, the projection of the INC patients onto the factor space is degraded in exactly the dimension that matters.
3. **Different normalisations.** The INC expression data are VST-normalised and TCGA is log2(FPKM + 1); the INC slides come from a different centre, scanner and staining protocol. No batch correction is applied anywhere in the project.
4. **MOFA does not find shared factors.** The variance decomposition splits cleanly into RNA-driven and WSI-driven factors, with no factor explaining substantial variance in both views. This is consistent with the weak Mantel correlation and is itself a result: at this sample size and with these representations, the two modalities do not share recoverable latent structure.
5. **MOFA-WSI-only reports R² = 0.00 %** while still yielding factor scores that classify at F1 = 0.446 on the test set with logistic regression (0.430 ± 0.036 in repeated CV; the best repeated-CV value, 0.436 ± 0.036, is obtained with SVM). The ten retained factors show nearly identical F statistics against subtype (11.73–13.87), a pattern consistent with redundant factors reproducing one residual signal rather than with informative histopathological structure. The baseline is reported with that caveat attached, not as a working model.
6. **Class encoding differs between phases.** Phases 1 and 2 use an explicit dictionary (LumA = 0, LumB = 1, Basal = 2); Phase 3 uses `LabelEncoder`, which sorts alphabetically (Basal = 0, LumA = 1, LumB = 2). Each notebook is internally consistent, but any comparison of saved predictions across phases must decode the labels before aligning them.
7. **Optimistic cross-validation.** In every phase, the repeated CV is run on the full cohort with hyperparameters tuned on the training partition, and the folds share training data. Nested cross-validation would be needed for an unbiased estimate, and the Wilcoxon *p*-values are approximate.
8. **Heterogeneous slide preprocessing.** 17 TCGA slides and all INC slides were preprocessed in-house, while the remainder came from an earlier pipeline. A batch effect between the two groups has not been ruled out.
9. **The hyperparameter search spaces are not identical across branches.** Four configurations were used, and they differ in the Logistic Regression and XGBoost spaces, in whether KNN is standardised, and in the search objective (macro-F1 everywhere except approaches E2–E5, which optimise accuracy). They are documented in Supplementary Table S3 and the selected values in Table S4. Part of the difference between branches may therefore reflect the breadth of the search rather than the representation. The evaluation protocol, by contrast, is identical throughout: the same partition, the same repeated cross-validation and the same reported metric.

## Third-party components and credits

* **KimiaNet** (Riasatian et al., *Medical Image Analysis*, 2021) and **UNI / UNI2-h** (Mahmood Lab) are used for feature extraction; their weights are not redistributed and are subject to their own licences (UNI2-h is gated on the Hugging Face Hub).
* **MOFA+** (Argelaguet et al., *Genome Biology*, 2020), via `mofapy2`.
* The preprocessing and feature-extraction pipeline of approach E5 (`E5_wsi_processing`) was developed by **J. S. Malagón** and is included here with his permission.

## Data availability

The publicly available cohort corresponds to The Cancer Genome Atlas Breast Invasive Carcinoma (TCGA-BRCA) project, an initiative that links clinical phenotypes with molecular genotypes in invasive breast cancer (Cancer Genome Atlas Network, 2012, Nature). Clinical, genomic, pathological, and histopathological imaging data are available on the Genomic Data Commons portal (Grossman et al. 2016) of the National Cancer Institute (https://portal.gdc.cancer.gov/projects/TCGA-BRCA). To construct the working cohort, successive filters were applied to the portal: first, cases from the TCGA-BRCA project were selected; then, the files were filtered by data type, retaining only diagnostic slide images and gene expression data by RNA-seq; finally, the selection was restricted to open access files. The INC RNA-seq data are available in the Gene Expression Omnibus under accession GSE280902. The INC histopathological images require institutional approval from the Instituto Nacional de Cancerología.

## Article and supplementary material

The compiled supplementary document of the article (Supplementary Tables S1–S14 and Supplementary Figures
S1–S12) is in `supplementary/`. The annexes of the thesis, in Spanish and including the functional
enrichment analyses (DAVID, GSEA) that are not part of the article, are in `thesis/Anexos.pdf`.

## Thesis vs. article

All notebooks are the ones used for the thesis. The multimodal branch has two notebooks:

| Notebook | Use |
|---|---|
| `03_Multimodal_branch/MOFA_UNI-Parches-Crop.ipynb` | Thesis version, kept unchanged |
| `03_Multimodal_branch/MOFA_UNI-Parches-Crop_article.ipynb` | Article version: reproduces the values reported in the article |

The differences between the thesis and the article are:

1. **Multilayer perceptron (MLP).** `E1_KimiaNet-Mosaic.ipynb` and `E3_UNI-Crop.ipynb` (section 5) train an MLP as a sixth classifier. Its training epoch was selected on the test set, so its result is optimistic. It is kept here as part of the thesis but is **not reported in the article**.
2. **Supplementary numbering.** The thesis version of the supplementary material had 15 tables, with the MLP in Table S5. In the article version that table was removed, and the former Tables S6–S15 are now S5–S14. The supplementary PDF in `supplementary/` follows the article numbering.
3. **External validation of E1.** The INC validation in `E1_KimiaNet-Mosaic.ipynb` is exploratory and is not reported in the thesis or in the article; both report only E3 as the histopathological branch.
4. **Similarity matrices and Mantel test.** The thesis notebook computes the WSI cosine similarity on uncentered embeddings (Mantel r = 0.112; histopathological gap = 0.0287; Luminal B not significant). The article notebook uses the embeddings L2-normalized and centered per feature, the same preprocessing used for the WSI view in MOFA+ (r = 0.174; gap = 0.048; significant in all three subtypes; Supplementary Tables S11 and S12). The only code difference is the input to `pdist` in step 2. In the article notebook, steps 1–3 were re-run in a later session after this change; the MOFA+ steps do not depend on them, which is why their execution counts are higher.
5. **MOFA+ multimodal vs. single-view.** Both notebooks compare the three MOFA+ latent spaces on the hold-out test set (step 3c: 0.907 vs. 0.896), as reported in the thesis. The last two cells of the article notebook add the repeated 5 × 3 cross-validation reported in the article, in which the RNA-only space is better than the multimodal one for all five classifiers (Supplementary Table S14).

## How to cite

If you use this code, please cite the article (citation to be added after publication) and the archived version of this repository: [https://doi.org/10.5281/zenodo.25314989](https://doi.org/10.5281/zenodo.25314989).
