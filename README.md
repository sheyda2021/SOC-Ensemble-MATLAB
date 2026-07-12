# 🌱 SOC-Ensemble-MATLAB

**Soil Organic Carbon Estimation from Hyperspectral Data using Multi-Model Ensemble Learning**

[![MATLAB](https://img.shields.io/badge/MATLAB-R2022a%2B-orange?logo=mathworks)](https://www.mathworks.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![R² Score](https://img.shields.io/badge/Best%20R%C2%B2-0.785-blue)]()
[![GitHub](https://img.shields.io/badge/GitHub-sheyda2021-black?logo=github)](https://github.com/sheyda2021)

---

## 📌 Overview

A complete **MATLAB pipeline** for estimating Soil Organic Carbon (SOC) from Vis-NIR hyperspectral reflectance data (400–2400 nm), augmented with auxiliary soil physicochemical parameters.

Six machine learning models are implemented, evaluated, and ensembled under a rigorous **10-fold stratified cross-validation** framework:

| Rank | Model | R² | RMSE (g/kg) | NRMSE (%) | RPD | NS |
|------|-------|----|-------------|-----------|-----|----|
| 🥇 1 | Weighted Ensemble | **0.7848** | 0.5975 | 16.28 | 2.163 | 0.78 |
| 🥈 2 | Stacking Ensemble | 0.7602 | 0.6307 | 17.44 | 2.049 | 0.75 |
| 🥉 3 | Gaussian Process Regression | 0.7546 | 0.6380 | 18.08 | 2.025 | 0.72 |
| 4 | PLSR | 0.7202 | 0.6813 | 19.67 | 1.897 | 0.68 |
| 5 | Gradient Boosting | 0.7134 | 0.6895 | 19.43 | 1.874 | 0.69 |
| 6 | Random Forest | 0.7068 | 0.6973 | 18.92 | 1.853 | 0.70 |

> RPD > 2.0 indicates models suitable for practical SOC quantification in field conditions.

---

## 📊 Results

### Model Comparison — Calibration & Validation
![Model Comparison](Screenshot%202026-07-12%20202023.png)

### PLSR Detail (Components = 12)
![PLSR Scatter](Screenshot%202026-07-12%20202038.png)

### Spectral Transfer Function (STF) Validation
![STF Validation](Screenshot%202026-07-12%20202052.png)

### Mean Spectral Reflectance by SOC Range
![Spectral Reflectance](Screenshot%202026-07-12%20202105.png)

---

## 🔬 Methodology

### 1. Spectral Preprocessing — Multi-Transform
Three preprocessing transforms are computed and concatenated:

| Transform | Steps |
|-----------|-------|
| **T1** | SG smoothing (order 2, window 11) → 1st derivative → SNV |
| **T2** | SG smoothing → 2nd derivative → SNV |
| **T3** | MSC (Multiplicative Scatter Correction) → SG smoothing → 1st derivative |

### 2. Feature Fusion
Spectral features are fused with 7 auxiliary soil parameters:

```
Bulk Density (BD) | pH | EC | CaCO₃ (CCE) | Clay | Sand | Silt
```

### 3. Feature Selection — RFE
OOB permutation importance from a preliminary Random Forest model.
Top **15%** of features retained for tree-based models; top **20%** for PLSR.

### 4. Cross-Validation
10-fold **stratified CV** — samples sorted by SOC value before fold assignment,
ensuring each fold represents the full SOC distribution.

### 5. Ensemble Strategies
- **Stacking:** GPR meta-learner trained on base model out-of-fold predictions
- **Weighted Ensemble:** weights optimized via `fminsearch` minimizing validation RMSE

---

## 📂 Repository Structure

```
SOC-Ensemble-MATLAB/
│
├── soc_ensemble_main.mlx            # Main MATLAB Live Script
│
├── Screenshot 2026-07-12 202023.png # Model comparison scatter plots
├── Screenshot 2026-07-12 202038.png # PLSR detail plot
├── Screenshot 2026-07-12 202052.png # STF validation
├── Screenshot 2026-07-12 202105.png # Spectral reflectance by SOC class
│
├── README.md
└── LICENSE
```

---

## ⚙️ Requirements

### Software
| Requirement | Version |
|-------------|---------|
| MATLAB | R2022a or later |
| Statistics and Machine Learning Toolbox | Required |
| Signal Processing Toolbox | Required |

### Data Files (not included — see note below)
| File | Description |
|------|-------------|
| `matched_data.mat` | Spectral matrix (n_samples × 2001 bands) + SOC labels |
| `final_data.xlsx` | Auxiliary soil parameters (BD, pH, EC, CCE, Clay, Sand, Silt) |

> ⚠️ **Note:** Raw field data cannot be shared publicly due to data ownership constraints. To run the pipeline on your own dataset, prepare `matched_data.mat` with fields `wavelengths`, `matched_spectra`, and `matched_soc`, and an Excel file with auxiliary parameters in the same column order.

---

## 🚀 Getting Started

```matlab
% 1. Place your data files in the project folder
% 2. Open soc_ensemble_main.mlx in MATLAB
% 3. Update file paths at the top of the script:

data      = load('matched_data.mat');
file_path = 'final_data.xlsx';

% 4. Run all sections (Ctrl+Enter or click Run)
```

---

## 📋 Dataset Description

| Parameter | Value |
|-----------|-------|
| Total samples | 154 |
| Spectral range | 400–2400 nm |
| Spectral resolution | ~1 nm (2001 bands) |
| SOC range | 0.1–7.7 g/kg |
| SOC classes | Low (0.1–0.7) · Medium (0.8–1.4) · High (1.6–7.7) |
| Auxiliary parameters | 7 (BD, pH, EC, CCE, Clay, Sand, Silt) |
| CV strategy | 10-fold stratified |

---

## 🔑 Key Spectral Bands (from RFE importance)

| Wavelength (nm) | Physical Interpretation |
|-----------------|------------------------|
| ~495 | Visible absorption edge — iron oxide minerals |
| ~730 | Red-edge transition |
| ~970 | O-H stretch overtone (soil moisture) |
| ~1416 | C-H stretch overtone — organic matter |
| ~2200–2400 | Al-OH bonds, clay mineral absorption |

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Sheyda Asadi**
🔗 [github.com/sheyda2021](https://github.com/sheyda2021)

---

*If you found this project useful, please consider giving it a ⭐ — it helps others discover the work and keeps the motivation going!*
