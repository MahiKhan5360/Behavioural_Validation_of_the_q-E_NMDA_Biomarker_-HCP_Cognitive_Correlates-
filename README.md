# Behavioural Validation of the qˆE NMDA Biomarker (HCP Cognitive Correlates)
# Behavioral Validation of a Resting-State NMDA Memory Biomarker
 
<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=flat-square&logo=python" />
  <img src="https://img.shields.io/badge/Status-Manuscript%20in%20Preparation-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Data-HCP%20Young%20Adult-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Parcellation-Schaefer--200-purple?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" />
</p>
<p align="center">
  <b>q̂_E = β / 2 &nbsp;·&nbsp; derived analytically &nbsp;·&nbsp; no model fitting &nbsp;·&nbsp; N = 50 HCP subjects</b>
</p>
---
 
> **One-line summary.** This project estimates NMDA receptor memory depth (`q̂_E`) from resting-state BOLD spectral exponents and shows that it predicts working memory and fluid intelligence — but *not* GABAergic response inhibition — demonstrating receptor-level mechanistic specificity unavailable to any existing resting-state biomarker.
 
---
 
## Table of Contents
 
- [Background](#background)
- [The Biomarker: q̂\_E](#the-biomarker-q̂_e)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Data](#data)
- [Pipeline](#pipeline)
- [Key Results](#key-results)
- [Interpretation](#interpretation)
- [Related Work](#related-work)
- [Citation](#citation)
- [License](#license)
---
 
## Background
 
Standard resting-state fMRI biomarkers — functional connectivity, ALFF, ReHo, autocorrelation length — are **phenomenological**: they describe statistical patterns in the BOLD signal without identifying which receptor systems produce them. None can answer: *is this a change in excitatory (NMDA) or inhibitory (GABA-A) dynamics?*
 
This project addresses that gap. Starting from the fractional Wilson–Cowan neural mass model — where excitatory and inhibitory populations are assigned Caputo fractional derivative orders motivated by receptor kinetics — we derive an **analytical scaling law** linking the BOLD spectral exponent to the excitatory fractional order. The result is a parameter-free biomarker, `q̂_E`, that can be read directly from any resting-state BOLD power spectrum.
 
This repository contains the **behavioral validation sub-project**: correlating `q̂_E` with NIH Toolbox cognitive measures in the Human Connectome Project and demonstrating receptor-level cognitive specificity.
 
---
 
## The Biomarker: q̂\_E
 
### Theoretical Origin
 
The fractional Wilson–Cowan model assigns asymmetric Caputo derivative orders to excitatory and inhibitory populations:
 
```
  C₀Dᵍᴱ E(t) = -E + Sₑ(wₑₑ·E - wₑᵢ·I + Iₑ)     q_E ≈ 0.4  (NMDA kinetics)
  C₀Dᵍᴵ I(t)  = -I  + Sᵢ(wᵢₑ·E  - wᵢᵢ·I + Iᵢ)    q_I ≈ 0.9  (GABA-A kinetics)
```
 
Linearising around the stable fixed point and computing the power spectral density yields the **analytical scaling law**:
 
```
  S(f)  ∝  f^(−β)     where     β ≈ 2 · q_E
```
 
Therefore, the NMDA excitatory memory depth can be estimated directly from any BOLD power spectrum, **without model fitting**:
 
```
  q̂_E  =  β / 2
```
 
### Empirical Confirmation
 
| Metric | Value |
|---|---|
| Regression slope (β on 2q̂_E) | 2.02 |
| R² across 200 cortical parcels | **0.981** |
| Group-mean β̄ | 0.721 |
| Group-mean q̂_E | 0.362 |
| Theoretical prediction (2 × 0.362) | 0.724 ✓ |
 
---
## Repository Structure
 
```
qE-behavioral-validation/
│
├── data/
│   ├── group_results.npz            # Pre-computed q̂_E matrix (50×200) + subject IDs
│   └── README_data.md               # Data provenance and access instructions
│
├── notebooks/
│   ├── 01_qE_network_means.ipynb    # Compute per-subject network-mean q̂_E
│   ├── 02_merge_behavioral.ipynb    # Merge with HCP behavioral CSV
│   ├── 03_partial_correlations.ipynb# Partial r + FDR + specificity analysis
│   └── 04_figures.ipynb             # Reproduce all publication figures
│
├── src/
│   ├── network_indices.py           # Schaefer-200 → Yeo-7 network parcel indices
│   ├── partial_corr.py              # Partial correlation (scipy only, no pingouin)
│   └── power_analysis.py            # Cohen (1988) power and sample size utilities
│
├── results/
│   ├── results_table.csv            # Full correlation table with FDR corrections
│   └── fig_qE_cognition.pdf         # Publication-ready 6-panel figure
│
├── requirements.txt
└── README.md
```
 
---
