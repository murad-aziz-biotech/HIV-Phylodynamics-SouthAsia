# Lineage-Specific Phylodynamics, Drug Resistance, and Cross-Border Transmission of HIV-1 in South Asia (2001–2026)

[![Python](https://shields.io)](https://python.org)
[![Bioinformatics](https://shields.io)]()
[![License: MIT](https://shields.io)](https://opensource.org)

## Overview
A reproducible evolutionary bioinformatics and molecular epidemiology pipeline investigating spatial-temporal surveillance disparities, standardized Stanford HIVdb genotypes, antiretroviral drug-resistance mutations (DRMs), date-randomized lineage-specific molecular clocks, and discrete-trait cross-border migration dynamics of HIV-1 *pol* sequences across all eight South Asian (SAARC) countries (**2001–2026**).

## Key Scientific Findings
* **Regional Surveillance Asymmetry (`n = 5,149` raw; `n = 5,044` post-QC):** Over 95% of publicly available HIV-1 *pol* records originated from **India (`3,586`; 69.6%)** and **Pakistan (`1,312`; 25.5%)**, compared to sparse representation in **Nepal (`100`)**, **Sri Lanka (`85`)**, and **Bangladesh (`66`)**, and zero valid sequences from **Afghanistan, Bhutan, or the Maldives**.
* **Standardized Subtypes & Antiretroviral DRMs (`n = 394` classified):** Stanford HIVdb genotyping confirmed Subtype C dominance in India (`95.4%`), Nepal (`92.3%`), Bangladesh (`81.8%`), and Sri Lanka (`57.5%`), versus Subtype A1 (`48.4%`) and CRF02_AG (`32.7%`) co-dominance in Pakistan. Overall, **49.2% (`194/394`)** of classified public sequences harbored ≥1 major NRTI, NNRTI, or PI resistance mutation.
* **Date-Randomized Lineage-Specific Molecular Clocks:** Partitioning major lineages yielded evolutionary substitution rates of **`8.58 × 10⁻⁴` substitutions/site/year (`R² = 0.21`)** for pan-regional **Subtype C (`n = 222`)** and **`5.11 × 10⁻⁴` substitutions/site/year (`R² = 0.15`)** for **Subtype A1 (`n = 82`)**, with both passing multi-replicate date-randomization testing.
* **Cross-Border Migration & Sampling Sensitivity:** Discrete-trait mugration modeling and equal-subsample sensitivity checks (`n ≤ 15/country`) demonstrated patterns consistent with cross-border viral exchange linking **India, Pakistan, and Nepal**.

## Bioinformatics Workflow & Tools
1. **Data Curation & Quality Filtering (`Biopython`, `Pandas`):** Automated merging of NCBI Virus FASTA sequences and metadata, removal of records with `>5%` ambiguous bases or missing collection dates.
2. **Stratified Subsampling & Genotyping:** Country-year stratified subsampling (`n = 443`) followed by automated querying against the **Stanford HIVdb Sierra GraphQL API** (`n = 394` classified).
3. **Alignment & Maximum-Likelihood Phylogenetics:** `MAFFT v7.505` (`--auto`) and `FastTree v2.1` (`GTR+Gamma`).
4. **Molecular Clock & Discrete-Trait Phylogeography:** `TreeTime v0.11.3` for strict molecular clock calibration, multi-replicate date-randomization testing, and asymmetric `mugration` transition modeling.

## Repository Contents
* `notebooks/` — Reproducible Google Colab / Jupyter notebooks for data filtering, HIVdb API screening, and phylodynamic inference.
* `Figure1_SouthAsia_Distribution.png` — Country-wise and temporal sampling distribution (2001–2026).
* `Figure2_Fixed_Lineage_Clocks.png` — Lineage-specific root-to-tip divergence regressions (Subtype C & Subtype A1).
* `Figure3_Upgraded_Subtypes_and_DRMs.png` — Stanford HIVdb subtype distribution and major DRM prevalence across South Asia.
* `Figure4_Fixed_Tree_and_Migration_Heatmap.png` — Time-scaled Subtype C phylogeny (`1982–2022`) and asymmetric transition rate (`Q_ij`) heatmap.
* `stanford_hivdb_subtypes_drms.csv` & `cleaned_metadata.csv` — Curated metadata, verified genotypes, and drug-resistance profiles.

## Author
**Murad Aziz**  
MPhil Biotechnology Researcher | Infectious Diseases & Molecular Pathology Laboratory (IDMPL), Quaid-i-Azam University, Islamabad, Pakistan.

