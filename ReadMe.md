# Unsupervised Spatial Quantification of Immune Exclusion in Triple-Negative Breast Cancer : Spatial-ID
> **One-line takeaway:**  
> An unsupervised spatial algorithm that detects *immune exclusion* by learning how close immune cells get to tumors — revealing a counterintuitive “siege” phenotype in non-responders.

---
## Project Overview
**Spatial-ID** is a computational bioinformatics pipeline designed to analyze spatial proteomics data (MIBI-TOF) and stratify cancer patients based on the physical architecture of their immune response.

Unlike traditional single-cell analysis which only counts cell abundance, this project quantifies **how cells interact**, specifically calculating the "Killing Distance" between cytotoxic T-cells and Tumor cells to identify **Immune Exclusion** (the failure of immune cells to penetrate the tumor core).

---

## The Biological Problem
Immunotherapy fails in ~70% of Triple-Negative Breast Cancer (TNBC) patients. A major cause is **Immune Exclusion**, where immune cells are present but physically blocked from entering the tumor by a stromal barrier.

* **The Challenge:** Pathologists can see this under a microscope, but quantifying it computationally across thousands of cells is difficult.
* **The Goal:** Develop an unsupervised machine learning algorithm to automatically distinguish **"Infiltrated" (Responder)** tumors from **"Compartmentalized" (Non-Responder)** tumors using spatial distance metrics.

---

## Methodology & The "Siege" Discovery

### 1. Dataset
Analyzed the **Keren et al. (Cell, 2018)** TNBC dataset, containing **170,000+ single cells** across 34 patients with spatially resolved protein expression (MIBI-TOF).

### 2. The Algorithm
-  **Harmonization:** Mapped 16+ specific cell phenotypes into abstract "Tumor" vs. "Immune" classes.
-  **Spatial Computation:** Calculated the Euclidean distance from every immune cell to its nearest tumor cell neighbor ($k=1$).
-  **Unsupervised Learning:** Used **K-Means Clustering** on the distance distributions to mathematically derive a decision boundary.
-  **Weighted Thresholding (LDA):** Refined the threshold using a **Sigma-Weighted** approach (Linear Discriminant Analysis logic) to account for the variance differences between tight "peritumoral" rings and diffuse infiltration.

### 3. The "Inverse" Discovery (The Siege Effect)
Initially, I hypothesized that *Lower Distance = Better Infiltration*. However, validation against ground-truth labels revealed the **opposite**:

| Phenotype | Distance Characteristic | The "Siege" Analogy | Clinical Status |
| :--- | :--- | :--- | :--- |
| **Compartmentalized** | **LOW** (< 1509 px) | **The Siege:** Immune cells are trapped in a dense ring *tightly hugging* the tumor border. | **Excluded (Non-Responder)** |
| **Mixed** | **HIGH** (> 1509 px) | **The Patrol:** Immune cells are diffused widely throughout the tissue, increasing average distance. | **Infiltrated (Responder)** |

**Conclusion:** Immune Exclusion in TNBC manifests as a "Peritumoral Accumulation" phenotype—cells are close, but stuck at the gate.

---

## Key Results

### Validation Metrics
The model was validated against the original pathologist diagnoses (Ground Truth).

* **Target Sensitivity (Recall):** **100%** (15/15 Excluded patients correctly identified).
* **Overall Accuracy:** **73.5%**
* **Key Finding:** The algorithm successfully flagged every single "Compartmentalized" patient, proving high sensitivity for detecting treatment resistance.

### Visual Proof
![alt text](image.png)
> *Figure 1: Boxplot demonstrating the "Inverse" relationship. Compartmentalized tumors (Orange) exhibit significantly lower mean immune-tumor distances than Mixed tumors (Green), confirming the "Siege" phenotype.*

---

## Limitations & Future Work (The "Misclassified 9")

While the model achieved 100% sensitivity for the target group, it misclassified ~26% of "Mixed" patients as "Excluded."

* **The Cause:** **High Immune Density.**
    In highly infiltrated tumors ("Hot" tumors), immune cells are so abundant that they become crowded. This crowding naturally shrinks the inter-cellular distance, tricking the algorithm into seeing a "Siege" pattern.
* **Proposed Solution:**
    Future versions of this pipeline will implement **Density Normalization**:
    $$\text{Normalized Score} = \frac{\text{Mean Distance}}{\sqrt{\text{Local Immune Density}}}$$
    This would distinguish between "Crowded Infiltration" (Good) and "Dense Exclusion" (Bad).

---
