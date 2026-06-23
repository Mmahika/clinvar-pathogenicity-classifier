# Genetic Variant Pathogenicity Classifier

## What this project does
DNA mutations (variants) can be harmless or disease-causing. Clinicians use databases like ClinVar to look up whether a variant has been seen before and whether it caused disease — but millions of variants remain unclassified. This project builds a machine learning pipeline that predicts whether a genetic variant is **pathogenic (disease-causing)** or **benign (harmless)** using real clinical genetics data.

## Dataset
- **Source:** [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) — the NIH's public database of genetic variants and clinical significance, used by clinicians and genetic counselors worldwide
- **Size:** 3.46 million variants after filtering to high-confidence labels
- **Class distribution:** 79% benign, 21% pathogenic (imbalanced — handled explicitly)

## Models compared

| Model | PR-AUC | Pathogenic Precision | Pathogenic Recall |
|---|---|---|---|
| Logistic Regression (baseline) | 0.283 | 0.23 | 0.68 |
| **Random Forest** | **0.740** | **0.60** | **0.74** |
| Neural Network (MLP) | 0.545 | 0.94 | 0.01 |

**Random Forest is the clear winner** with a PR-AUC of 0.740 — a 2.6x improvement over the logistic regression baseline.

## Why PR-AUC and not accuracy?
The dataset is imbalanced (79/21). A model that predicts benign for every variant achieves 79% accuracy while catching 0% of dangerous mutations — a clinically useless result. Precision-Recall AUC is a more honest metric: it measures how well the model specifically identifies pathogenic variants, which is the actual clinical goal.

## Key findings
1. **Genomic position (Start) was the single most predictive feature at 61% importance** — certain genomic regions encode critical proteins, and the model learned their locations without being explicitly told about gene functions
2. **The neural network failed interestingly** — sklearn's MLP has no class_weight parameter, so it predicted benign for nearly everything, achieving 79% accuracy with 1% pathogenic recall. This illustrates why accuracy alone is meaningless on imbalanced datasets
3. **Random Forest balanced precision and recall well** — 60% precision and 74% recall on the pathogenic class, meaning it catches most dangerous variants without drowning clinicians in false alarms

## Feature engineering decisions
- Collapsed 20+ raw ClinVar labels into binary pathogenic/benign, excluding Uncertain Significance from training
- Engineered variant_length from Start/Stop positions
- Applied ordinal encoding to ReviewStatus (has a natural quality ordering)
- One-hot encoded variant Type and Origin
- Grouped rare categories into Other to avoid sparse columns

## Limitations (important)
- This model is **not clinically usable** — real variant classification requires family history, functional studies, and expert review beyond what ClinVar tabular data captures
- High importance of genomic position suggests the model may partially be memorizing historically reported positions rather than learning fully generalizable biological rules
- Uncertain Significance variants (the largest category at 4.6M) were excluded from training — applying the model to these is an interesting future direction

## Tech stack
Python, pandas, scikit-learn, matplotlib

## Files
- `clinvar_classifier.ipynb` — full pipeline from data download to model comparison
- `final_comparison.png` — model comparison visualization
- `lr_confusion_matrix.png` — logistic regression confusion matrix
- `rf_confusion_matrix.png` — random forest confusion matrix
