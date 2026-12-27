# TumorScope-XAI

**Leakage-Aware Brain Tumor MRI Classification with Duplicate-Cluster Auditing and Explanation-Consistency Analysis** — Submitted to ICTRI 2026.

**Author:** Md. Ashikur Rahaman — Department of CSE, Daffodil International University, Dhaka, Bangladesh.

## About
A duplicate-audited benchmark on a public Brain Tumor MRI dataset: 7,200 images reduced to 7,013 exact-unique, perceptual-hash cluster split (train 4,909 / validation 1,052 / test 1,052), ML baselines and deep classifiers with explanation-consistency auditing.

## Results
- Best single model ResNet50: **95.06%** test accuracy
- Ensemble: **94.87%** — honestly below the best single model, reported as such.

## Limitations
Public secondary benchmark only; no patient-level identifiers or external validation. **Not clinical diagnostic performance.**

## Contents
- `BrainTumor_ICTRI2026.ipynb` — full executed notebook
- `paper/main.tex`, `paper/ref.bib` — paper source (figures/PDF not included in this repo)

## Run
Open the notebook in Google Colab or Jupyter and run top to bottom; dataset download cells are included.
