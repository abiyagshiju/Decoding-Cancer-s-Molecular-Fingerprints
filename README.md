<div align="center">

# 🧬 Decoding Cancer's Molecular Fingerprints

### Mutational Signatures & Driver Gene Patterns in Breast Cancer

**TCGA-BRCA · COSMIC SBS · NMF · Machine Learning · Survival Analysis**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-NMF%20%7C%20RF%20%7C%20SVM-F7931E?logo=scikitlearn&logoColor=white)
![lifelines](https://img.shields.io/badge/lifelines-Kaplan--Meier%20%7C%20Cox-6A1B9A)
![Runtime](https://img.shields.io/badge/Runtime-~15--25%20min-4CAF50)

*A single-notebook, end-to-end pipeline: from 96-channel mutation spectra to subtype classification and survival.*

</div>

---

## ✨ What this project does

Every tumour carries a scar pattern left by the processes that damaged its DNA: ageing, APOBEC enzyme activity, faulty DNA repair (HRD), and more. This notebook:

1. 🔍 **Extracts** mutational signatures from a breast cancer cohort using Non-negative Matrix Factorisation (NMF)
2. 🧩 **Matches** them to reference COSMIC SBS signatures by cosine similarity
3. 🎯 **Compares** signature exposure across molecular subtypes (Luminal A, Luminal B, HER2-enriched, TNBC)
4. 🤖 **Classifies** TNBC vs Luminal A from signature exposures alone
5. 📉 **Links** signatures to patient survival with Kaplan-Meier curves and Cox regression

## 🗺 Pipeline

```
Install ─► Download ─► Preprocess ─► NMF (K=2–8) ─► COSMIC match
                                                         │
        Dashboard ◄─ Survival ◄─ ML (RF/SVM/LR) ◄─ Subtype analysis
```

| # | Section | Highlights |
|---|---------|------------|
| 1–2 | Setup | `lifelines`, `imbalanced-learn`, `scikit-learn`, `seaborn` |
| 3 | Data acquisition | cBioPortal API (TCGA-BRCA) + COSMIC download, with caching |
| 4 | Synthetic cohort | 987-patient fallback cohort if downloads fail |
| 5 | EDA | TMB by subtype, subtype mix, BRCA1/2 rate, 96-channel spectrum |
| 6 | Rank selection | NMF for K = 2–8, 20 initialisations, reconstruction error + stability |
| 7 | Decomposition | K = 5, best of 100 initialisations, cosine match to COSMIC |
| 8 | Subtype analysis | Kruskal-Wallis tests per signature, SBS3 vs BRCA status |
| 9 | ML | Random Forest, SVM (RBF), Logistic Regression · 5-fold CV · SMOTE |
| 10 | Survival | Kaplan-Meier + log-rank, penalised Cox PH model |
| 11–12 | Dashboard & export | Summary figure + CSV results |

## 🚀 Quick start

1. Open `breast_cancer_mutational_signatures_fixed.ipynb` in [Google Colab](https://colab.research.google.com/)
2. **Runtime → Run all** (standard Colab, ~12 GB RAM, about 15–25 minutes)
3. Figures and CSVs are written to the working directory

Or locally:

```bash
pip install lifelines imbalanced-learn requests pandas numpy \
            scikit-learn matplotlib seaborn scipy statsmodels tqdm
jupyter notebook breast_cancer_mutational_signatures_fixed.ipynb
```

## 📊 Results from the included run

> ⚠ **Read this first:** in the saved run, both the cBioPortal mutation download and the COSMIC download failed, so the notebook automatically used its **synthetic fallback cohort** (n = 987) and a **simplified five-signature COSMIC-like reference**. The numbers below describe that synthetic data, not real TCGA patients.

**Cohort (synthetic):** Luminal A 497 · Luminal B 200 · TNBC 169 · HER2-enriched 121 · median TMB 73

**TNBC vs Luminal A classification (5-fold CV, SMOTE):**

| Model | AUC | Accuracy | Sensitivity | Specificity | F1 |
|-------|:---:|:--------:|:-----------:|:-----------:|:--:|
| Random Forest | 0.779 | 0.757 | 0.562 | 0.823 | 0.540 |
| SVM (RBF) | 0.790 | 0.773 | 0.651 | 0.815 | 0.593 |
| **Logistic Regression** | **0.824** | 0.769 | 0.716 | 0.787 | 0.611 |

**Signature exposure differs significantly by subtype** (Kruskal-Wallis, all p < 1e-8 across the five components).

**Survival:** Cox PH fitted on 987 patients, 164 events.

### Known limitations of this run

- **Signature matching is degenerate.** Three of the five NMF components matched SBS2, and SBS3 (the HRD signature) was never recovered. The SBS3 vs BRCA status test therefore did not run.
- **Paper values are not reproduced.** The table at the end of the notebook (AUC 0.912, SBS3 in TNBC 38.2%, etc.) lists targets from the source paper, not results from this run.
- Duplicate signature labels are disambiguated in the plots as `SBS2`, `SBS2_2`, `SBS2_3`.

## 🔬 Using real data

The notebook tries cBioPortal automatically. If you get the real data:

1. Download TCGA-BRCA from [cBioPortal](https://www.cbioportal.org/study/summary?id=brca_tcga)
2. Download reference signatures from [COSMIC](https://cancer.sanger.ac.uk/signatures/sbs/) (the hard-coded URL in the notebook currently returns 404, so grab the file manually)
3. Build a 96 × N `mut_matrix` of trinucleotide counts and a matching `clinical_df`
4. Re-run from Section 5

With the full COSMIC reference, matching to SBS1/2/3/5/13 should be far more meaningful than with the simplified reference.

## 📁 Outputs

| File | Contents |
|------|----------|
| `fig1_cohort_overview.png` | TMB, subtype mix, BRCA1/2 rate |
| `fig2_spectrum.png` | Cohort-wide 96-channel spectrum |
| `fig4_signatures.png` | Extracted signature profiles |
| `fig8_roc.png` | ROC curves and model comparison |
| `fig9_*.png` | Feature importance |
| `fig10_*.png` | Kaplan-Meier curves |
| `results_full_analysis.csv` | Per-patient clinical data + exposures |
| `results_exposures.csv` | Signature exposure matrix |
| `results_mean_exposure_by_subtype.csv` | Mean exposure per subtype |
| `results_model_performance.csv` | Classifier metrics |

## 🎨 Subtype colour key

🟢 Luminal A · 🔵 Luminal B · 🟠 HER2-enriched · 🔴 TNBC

## 🛠 Tech stack

`numpy` · `pandas` · `scipy` · `scikit-learn` · `imbalanced-learn` · `lifelines` · `matplotlib` · `seaborn` · `tqdm`

## 📚 Data sources

- **TCGA-BRCA** via [cBioPortal](https://www.cbioportal.org/)
- **COSMIC Mutational Signatures** (SBS) from the [Sanger Institute](https://cancer.sanger.ac.uk/signatures/)

## ⚖ Disclaimer

This is a research and educational notebook. It is not a diagnostic tool and should not be used for clinical decisions.
