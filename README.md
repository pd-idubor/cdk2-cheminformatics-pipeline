# CDK2 Cheminformatics Workflow

A predictive cheminformatics pipeline targeting Cyclin-dependent kinase 2 (CDK2). The workflow curates public bioactivity records from ChEMBL, evaluates QSAR regression models with scaffold-aware validation, defines a quantitative applicability domain (AD) to flag unreliable extrapolations, and screens the COCONUT natural product library to prioritize structurally similar, natural-product-like candidates.

> **Status:** Complete (Notebooks 01–05).

## Summary

A QSAR regression model (XGBoost on Morgan fingerprints) was trained on 2,044 curated CDK2 inhibitors from ChEMBL. Evaluated on unseen Murcko scaffolds, typical prediction error is ~1.0 pIC₅₀ unit (~9-fold in IC₅₀), making the model suitable for relative compound ranking rather than exact potency estimation.

Screening the COCONUT natural product library (`coconut_csv_lite-12-2026`, 738,793 entries) placed 13,070 entries (1.8% of the 712,503 size-eligible entries) inside the model's 0.40 applicability domain. Unfiltered top predictions were dominated by synthetic analogs of known CDK2 inhibitors; filtering by natural-product likeness (≥ 0.0) and clustering by similarity surfaced staurosporine-type indolocarbazoles, flavones, and aristolactams whose nearest training neighbors are known kinase inhibitors. Overall, the screen recovers known kinase-inhibitor chemotypes rather than identifying novel leads. All results are computational and have not been experimentally tested.


---

## Project Specifications

| Item | Detail |
|---|---|
| Target | Cyclin-dependent kinase 2 (*Homo sapiens*) |
| UniProt | [P24941](https://www.uniprot.org/uniprotkb/P24941) |
| ChEMBL Target | [CHEMBL301](https://www.ebi.ac.uk/chembl/target_report_card/CHEMBL301/) (retrieved October 2026)|
| Data Endpoint | IC50 (nM, standard relation "="), converted to pIC50 (M) |
| Screening Library | COCONUT, lite release (coconut_csv_lite-12-2026, 738,793 entries) |

## Pipeline Overview

- [x] **1. Data curation (`01`):** Programmatic retrieval of CDK2 IC50 records from ChEMBL, cleaning, and logged record of filtering steps.
- [x] **2. Chemical space analysis (`02`):** Drug-likeness, PAINS structural alerts, Murcko scaffolds, chemical space maps, and scaffold-based train/holdout split.
- [x] **3. QSAR modelling & applicability domain (`03–04`):** Feature and algorithm benchmarking (Morgan fingerprints vs. RDKit descriptors; Random Forest vs. XGBoost) under random and scaffold cross-validation, holdout evaluation, and (nearest-neighbor Tanimoto) applicability domain definition.
- [x] **4. Virtual screening (`05`):** Two-stage Tanimoto triage and XGBoost potency prediction across COCONUT, filtering by applicability domain (≥ 0.40) and natural-product likeness, Butina similarity clustering, and PubChem candidate review.

## Results Summary

### 1. Data Curation (Notebook 01)

| Curation Step | Remaining Records / Molecules |
|---|---|
| ChEMBL IC50 records (exact values, binding assays, confidence score ≥ 8, duplicates removed) | 2,763 records |
| After removal of records with missing structures | 2,759 records (2,104 molecules) |
| Structure standardization and aggregation of repeat measurements (median) | 2,085 molecules |
| Removal of molecules with repeat measurement spread > 1.0 log unit | 2,044 molecules |

### 2. Chemical Space and Partitioning (Notebook 02)
- 93.4% of curated compounds pass Lipinski's Rule of Five and 94.5% satisfy Veber's rules.
- 169 molecules (8.3%) trigger a PAINS alert and were retained with flags. Alert prevalence is comparable between actives (7.7%) and inactives (9.4%), but rises among highly potent compounds (pIC50 ≥ 7.0: 11.2% vs. 6.5% for the remainder). About a third of the flagged potent compounds belong to a single azo-indole series.
- Molecules were split by Murcko scaffold into 1,681 training and 363 holdout compounds, with no shared scaffolds between sets.


| Global Chemical Space (PCA) | Local Structure (t-SNE) |
| :---: | :---: |
| <img src='figures/chemical_space_pca.png' alt='CDK2 Chemical Space PCA' width='445'> | <img src='figures/chemical_space_tsne.png' alt='CDK2 Chemical Space t-SNE' width='455'> |
| *PCA of Morgan fingerprints colored by pIC₅₀ (the first two components explain about 12% of the variance)* | *t-SNE of the same fingerprints* |


<details>
<summary><strong>View Top Murcko Scaffolds</strong></summary>
<p align='center'>
  <img src='figures/top_scaffolds.png' alt='Top Murcko Scaffolds' width='650'>
</p>
</details>

### 3. QSAR Modelling and Validation (Notebooks 03–04)

#### Cross-Validation Comparison (Training Set Only, Notebook 03)

| Cross-Validation Type | R² | RMSE |
|---|---|---|
| Random Split | ~0.68 | ~0.72 |
| Scaffold Split | ~0.51 | ~0.88 |

Random cross-validation inflates performance due to close structural analogs appearing in both training and validation folds. Scaffold cross-validation provides a more realistic estimate. **Morgan fingerprints with XGBoost** achieved the highest average scaffold score (R² = 0.513, RMSE = 0.877) and was selected. Differences between feature types and models were smaller than the variation between tests, so this was a tie broken by the slightly higher average.

#### Final Holdout Evaluation (Notebook 04)

| Model | R² | RMSE | Bias |
|---|---|---|---|
| XGBoost (Morgan) | **0.435** | **0.951** | **-0.058** |
| Baseline (Mean) | -0.086 | 1.319 | — |

On unseen scaffolds, typical prediction error is approximately one pIC50 unit (~9-fold in IC50), making the model useful for relative molecule ranking rather than exact potency determination.

#### Applicability Domain (Notebook 04)

Nearest-neighbor Tanimoto similarity was computed from each holdout molecule to its closest analog in the training set (`Spearman r = -0.38` between similarity and absolute error). Prediction error is lowest when close training analogs exist (RMSE = 0.71 above 0.60 similarity) and highest for unfamiliar scaffolds (RMSE = 1.23–1.59 at or below 0.40). An applicability domain cutoff of **`0.40` Tanimoto similarity** was chosen:

| Domain Classification | Molecules | RMSE | Mean Bias (Predicted − Measured) |
|---|---|---|---|
| **Inside Domain (≥ 0.40)** | **301 (83%)** | **0.81** | **+0.06** |
| **Outside Domain (< 0.40)** | **62 (17%)** | **1.46** | **-0.61** |

Outside the applicability domain the model tends to underpredict (mean error -0.61). Several molecules with measured pIC50 of 7 to 8 are predicted at around 5.5. Because the `0.40` cutoff was selected after inspecting holdout error bins, these stratified figures characterize this holdout split rather than an external test set.


| Holdout Parity and Applicability Domain Analysis |
| :---: |
| <img src='figures/holdout_and_domain.png' alt='Holdout Parity Plot' width='800'> |
| *Holdout parity plot colored by similarity above or below 0.40 (left) and stratified RMSE across similarity bins (right) on the holdout set.* |

### 4. Virtual Screening of COCONUT (Notebook 05)

The COCONUT lite release (`coconut_csv_lite-12-2026`, 738,793 entries across 489,861 unique parent IDs) was screened in two stages:

| Step | Molecules |
|---|---|
| Total Entries | 738,793 |
| Unparseable structures | 4 |
| Outside the size range of the training molecules (8 to 78 heavy atoms) | 26,286 |
| Usable (size-eligible) | 712,503 |
| Passed Stage 1 triage (Tanimoto ≥ 0.30) | 65,687 |
| **Inside the applicability domain (Tanimoto ≥ 0.40)** | **13,070 (1.8% of usable)** |
| Of these, same 2D connectivity as a training molecule (ignoring stereochemistry) | 134 |
| Of these, unique structures (stereoisomers counted once) | 9,950 |
| Similarity ≥ 0.60 / 0.40 to 0.60 | 873 / 12,197 |

**Funnel calibration.** Full standardization is computationally expensive and was run only on molecules passing the 0.30 Stage 1 pre-filter. On a 1,000-compound random sample where all 974 size-eligible molecules underwent full cleaning, 1 of the 22 compounds inside the 0.40 domain had been excluded at Stage 1 (maximum similarity shift 0.135); full-library inside-domain counts may therefore slightly undercount true coverage.

**Drug-likeness and structural alerts** (share of molecules):

| | CDK2 training set | COCONUT within domain | COCONUT just outside domain |
|---|---|---|---|
| Passes Lipinski | 93.4% | 73.6% | 82.9% |
| Passes Veber | 94.5% | 66.8% | 79.2% |
| Has a PAINS alert | 8.3% | **31.1%** | 17.3% |

The most frequent PAINS alerts inside the domain are catechol (catechol_A, 3,024) and indole (indol_3yl_alk, 790) motifs, which are common in plant polyphenols and alkaloids. Alerts were retained as diagnostic flags.

**Natural-product filter.** COCONUT provides a natural-product-likeness score for every entry (median 1.25 across the full library and 0.81 inside the domain). Without filtering, 48 of the top 50 hits scored below 0 (synthetic-like analogs). Restricting to `NP-likeness ≥ 0.0` removed 4,742 of 9,850 unseen in-domain candidates, leaving 5,108 candidates.

**Shortlist and clustering.** Among the top 50 filtered candidates, 43 pass Lipinski rules, 43 pass Veber rules, 7 carry a PAINS alert, and 11 are predicted more than 1.0 unit above their closest training molecule. The top 15 are predicted at pIC₅₀ 6.7–7.1; given the ~1.0-unit holdout error, individual rankings are approximate. To prevent close analogs of a single chemotype from dominating, the top 500 PAINS-free candidates (from 3,508) were clustered using the Butina algorithm (`Tanimoto distance cutoff = 0.40`), yielding 151 clusters led by indolocarbazole (staurosporine-type), flavone, and aristolactam derivatives

**Candidate review.** Structure lookups in PubChem (December 24, 2026) of the top 10 cluster representatives confirmed that all 10 structures exist in PubChem—three with common names (**zotiraciclib**, **oldhamactam**, and **divicine**) and seven recorded only under systematic IUPAC names (grouped by chemical class below). None was found to be both unreported and well supported by the model: the closest training analogs are known kinase inhibitors, and for divicine the prediction rests on a single training measurement (`CHEMBL291324`, *n* = 1). Overall, the screen recovers known kinase-inhibitor chemotypes rather than identifying novel leads. Full review details are saved in `results/tables/candidate_review.csv`.

<details>
<summary><strong>View Top 10 Cluster Representatives (PubChem Review)</strong></summary>

| Rank | COCONUT ID | PubChem Name (`*` = class assigned from structure) | Pred pIC₅₀ | Nearest Training | Measured | Note |
| :---: | :--- | :--- | :---: | :--- | :---: | :--- |
| 1 | `CNP0278084.0` | Polymethoxylated flavone* | 7.08 | `CHEMBL50` | 4.40 | On the 0.40 domain boundary; predicted 2.7 units above quercetin |
| 2 | `CNP0074336.1` | **Zotiraciclib** (TG02, SB-1317) | 6.93 | `CHEMBL2035044` | 7.66 | Synthetic macrocyclic kinase inhibitor; passed NP filter (`0.65`) |
| 3 | `CNP0376875.0` | Aristolactam-type* | 6.92 | `CHEMBL388956` | 6.85 | Closest training molecule is an aristolactam derivative (`6.9`) |
| 4 | `CNP0554764.1` | Staurosporine-type* | 6.89 | `CHEMBL574737` | 7.52 | Leader of the indolocarbazole cluster |
| 5 | `CNP0113589.0` | Biflavone* | 6.84 | `CHEMBL16171` | 5.84 | `MW = 566.5`; fails Lipinski and Veber rules |
| 6 | `CNP0596937.0` | **Oldhamactam** | 6.80 | `CHEMBL609040` | 7.46 | Trimethoxy aristolactam; has a ChEMBL record (`CHEMBL412823`), CDK2 data not checked |
| 7 | `CNP0561845.0` | **Divicine** | 6.68 | `CHEMBL291324` | 8.05 | Prediction rests on a single training neighbor (`n = 1`) |
| 8 | `CNP0265727.1` | 7-Hydroxystaurosporine-type* | 6.66 | `CHEMBL574737` | 7.52 | Close to the training neighbor; separate cluster |
| 9 | `CNP0111941.0` | Flavone sulfate* | 6.66 | `CHEMBL50` | 4.40 | Predicted 2.3 units above quercetin |
| 10 | `CNP0147980.0` | Carbazole alkaloid-type* | 6.62 | `CHEMBL409731` | 8.68 | Predicted 2.1 units **below** its nearest neighbor |

</details>
.

| COCONUT Similarity & Potency Distributions |
| :---: |
| <img src='figures/coconut_screening.png' alt='COCONUT Screening Distributions' width='800'> |
| *Distribution of Stage 1 Tanimoto similarities across size-eligible COCONUT entries (left) and predicted vs. measured pIC₅₀ distributions inside the applicability domain (right).* |

| Top Cluster Representatives vs. Nearest Training Analogs |
| :---: |
| <img src='figures/top_diverse_np_hits.png' alt='Top Cluster Representatives' width='800'> |
| *Top six Butina cluster representatives (NP-likeness ≥ 0.0, PAINS-free) paired with their closest CDK2 training ligands.* |


## Limitations

- **Noisy training labels.** ChEMBL combines CDK2 alone, CDK2/cyclin A, and CDK2/cyclin E assays in different formats, and assays assigned to a related protein (confidence score 8) were kept, which limits achievable model accuracy.
- **Optimistic holdout.** Scaffold splitting reduces but does not eliminate analog overlap: 65% of holdout molecules still have a training analog above 0.60 similarity, so holdout metrics are likely slightly optimistic for genuinely new chemotypes.
- **Narrow reach and rough ranking.** Only 1.8% of usable COCONUT entries fall inside the applicability domain, mostly in the 0.40 to 0.60 similarity band where typical error is ~1.0 pIC₅₀ unit, and individual predictions can rest on a single training neighbor (e.g., divicine via `CHEMBL291324`). Outside the domain predictions are not reported, and on the holdout they tended to underpredict (mean error -0.61).
- **Heuristic natural-product filter.** The natural-product-likeness cutoff (≥ 0.0) is a judgment-based threshold that excluded most synthetic purine analogs but still admitted at least one synthetic kinase inhibitor (zotiraciclib).
- **Scope of the method.** Model settings were fixed without tuning, 2D fingerprints cannot distinguish stereoisomers, and no docking, selectivity profiling against related kinases such as CDK1, or laboratory testing was done, so all hits are computational suggestions.

## Repository Structure

```text
cdk2-cheminformatics-pipeline/
├── README.md
├── environment.yml
├── data/
│   ├── raw/                 # Raw ChEMBL download
│   ├── processed/           # Curated, flagged, and featured tables
│   └── external/            # COCONUT download
├── notebooks/
│   ├── 01_data_retrieval_and_curation.ipynb
│   ├── 02_chemical_space_and_filters.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_holdout_and_applicability.ipynb
│   └── 05_screening.ipynb
├── models/                  # Serialized final model (joblib)
├── results/
│   └── tables/              # Cross-validation results, holdout results, and settings
└── figures/                 # Exported plots
```

## Setup and Usage

```bash
# Clone the repository and navigate into it
git clone https://github.com/pd-idubor/cdk2-cheminformatics-pipeline.git
cd cdk2-cheminformatics-pipeline

# Create and activate the environment
conda env create -f environment.yml
conda activate cdk2-env

# Launch Jupyter Lab
jupyter lab
```

Execute the notebooks in `notebooks/` sequentially from `01` through `05`. Random seeds (`SEED = 42`) are fixed across splits and estimators for reproducibility.

Before running Notebook `05`, download `coconut_csv_lite-12-2026.zip` from [COCONUT](https://coconut.naturalproducts.net/download), extract the CSV, and save it as `data/external/coconut_lite.csv` (excluded from Git due to file size). Intermediate outputs from Stages 1 and 2 are cached in `data/processed/` unless `FORCE_RERUN = True`.


## Data Sources

- **ChEMBL:** Target [CHEMBL301](https://www.ebi.ac.uk/chembl/target_report_card/CHEMBL301/) (retrieved October 2026)
- **UniProt:** Entry [P24941](https://www.uniprot.org/uniprotkb/P24941) (Human CDK2)
- **COCONUT:** Lite release (`coconut_csv_lite-12-2026.zip`) from [coconut_csv_lite-12-2026](https://coconut.naturalproducts.net/download) (Chandrasekhar et al., *Nucleic Acids Research*, 2025, 53(D1), D634)
- **PubChem:** [Database](https://pubchem.ncbi.nlm.nih.gov/) (structure-based candidate verification, December 2026)

## Author

*Precious Idubor*