# Metabolic Control of Genome Stability and Cellular Stress Adaptation

A reproducible computational framework for exploring how **cellular metabolism, mitochondrial bioenergetics, DNA repair, replication stress, and genome stability interact to determine cell fate**.

This repository accompanies a proposed research programme focused on the hypothesis that:

> **Metabolic state establishes the biochemical operating conditions under which genome-maintenance pathways function.**

The project combines literature-benchmarked synthetic data, mechanistic simulation, statistical analysis, functional-genomics modelling, drug-response analysis, and interpretable machine learning to examine how cells transition from homeostasis to stress adaptation, vulnerability, and replication catastrophe.

---

## Scientific rationale

DNA replication and DNA repair do not operate independently of cellular physiology. ATP availability, mitochondrial respiration, redox balance, aspartate synthesis, nucleotide availability, and metabolic plasticity can all influence whether a cell successfully completes DNA synthesis and repairs replication-associated damage.

The framework therefore connects:

```text
Mitochondrial respiration
        ↓
ATP / redox / aspartate
        ↓
Nucleotide availability
        ↓
DNA replication-fork dynamics
        ↓
DNA repair and fork protection
        ↓
Genome stability
        ↓
Cell survival or replication catastrophe
```

The model is particularly concerned with interactions between metabolic state and homologous-recombination deficiency, including BRCA2/RAD51-associated fork protection, PARP sensitivity, POLQ dependence, and replication-stress buffering.

---

## Repository goals

This repository is designed to:

1. simulate biologically plausible datasets for genome-stability research;
2. benchmark simulation assumptions against peer-reviewed journal-indexed primary literature;
3. demonstrate rigorous statistical analysis of genotype × metabolism × replication-stress interactions;
4. model DNA-repair and metabolic rescue experiments;
5. simulate PARP-inhibitor dose-response relationships;
6. simulate CRISPR genetic-dependency screens;
7. identify systems-level cellular stress states using multivariate analysis;
8. predict replication catastrophe from upstream metabolic and genetic variables;
9. generate publication-quality figures and analysis tables;
10. provide a foundation that can later be replaced with experimental cell-line, organoid, CRISPR, metabolomic, proteomic, or clinical datasets.

---

# Project structure

```text
Metabolic_Control_Genome_Stability_Analysis/
│
├── Metabolic_Control_Genome_Stability_Synthetic_Analysis.ipynb
├── Metabolic_Control_Genome_Stability_Synthetic_Analysis_executed.ipynb
├── README.md
├── .gitignore
│
├── data/
│   └── simulated/
│       ├── synthetic_metabolic_genome_stability_dataset.csv
│       ├── synthetic_olaparib_dose_response.csv
│       └── synthetic_CRISPR_screen_raw.csv
│
└── outputs/
    ├── figures/
    │   ├── Metabolic_Control_Genome_Stability_Overview.png
    │   ├── distribution_*.png
    │   ├── fork_speed_factorial.png
    │   ├── fork_speed_model_coefficients.png
    │   ├── fork_protection_high_stress.png
    │   ├── fork_protection_vs_gammaH2AX.png
    │   ├── RAD51_by_HR_status.png
    │   ├── nucleotide_pool_by_metabolic_state.png
    │   ├── aspartate_vs_EdU.png
    │   ├── PCA_stress_state_map.png
    │   ├── correlation_matrix.png
    │   ├── effect_size_forest.png
    │   ├── olaparib_dose_response.png
    │   ├── CRISPR_dependency_volcano.png
    │   ├── ML_ROC_replication_catastrophe.png
    │   └── ML_permutation_importance.png
    │
    └── tables/
        ├── condition_summary.csv
        ├── fork_speed_factorial_regression.csv
        ├── metabolic_state_summary_HRP.csv
        ├── key_effect_sizes.csv
        ├── PCA_loadings.csv
        ├── olaparib_fitted_IC50.csv
        ├── synthetic_CRISPR_differential_dependencies.csv
        ├── replication_catastrophe_ML_metrics.csv
        └── ML_permutation_importance.csv
```

---

# Analysis overview

## 1. Synthetic factorial experiment

The main simulated experiment combines:

- **8 cell-line models**
- homologous-recombination-proficient and **BRCA2-deficient** states
- **4 metabolic conditions**
  - Control
  - ETC impaired
  - ATP limited
  - Aspartate rescue
- **3 replication-stress levels**
  - None
  - Moderate
  - High
- multiple biological replicates

The resulting dataset contains metabolic, replication, repair, genome-instability, and cell-fate measurements.

### Simulated variables

#### Metabolism and bioenergetics

- relative oxygen-consumption rate, OCR
- relative ATP
- relative aspartate
- relative nucleotide-pool index

#### DNA replication and repair

- replication-fork speed, kb/min
- stalled-fork protection ratio
- RAD51-positive cells
- γH2AX foci

#### Genome instability

- micronuclei frequency
- DNA-synthesis activity by EdU incorporation

#### Cell fate

- viability
- probability of replication catastrophe
- binary replication-catastrophe outcome

---

# Core biological questions

## Does metabolic impairment slow DNA replication?

The notebook tests whether loss of respiratory or energetic capacity decreases nucleotide availability and replication-fork progression.

The factorial model evaluates:

```text
HR status × metabolic state × replication stress
```

using cluster-robust regression to account for repeated observations from the same cell-line background.

---

## Does BRCA2 deficiency compromise stalled-fork protection?

BRCA2-deficient cells are simulated with impaired RAD51-associated fork protection under replication stress.

The analysis examines relationships among:

```text
BRCA2 status
    ↓
RAD51 competence
    ↓
fork protection
    ↓
DNA damage
    ↓
genome instability
```

---

## Can aspartate rescue replication under respiratory impairment?

Mitochondrial electron transport contributes to proliferative metabolism partly by supporting aspartate synthesis.

The notebook therefore models:

```text
ETC inhibition
    ↓
reduced aspartate
    ↓
reduced nucleotide availability
    ↓
reduced DNA synthesis
```

followed by an aspartate-rescue condition:

```text
ETC inhibition
    +
aspartate rescue
    ↓
partial nucleotide restoration
    ↓
improved DNA synthesis and viability
```

This allows energetic failure to be distinguished from a specific biosynthetic bottleneck.

---

# Statistical analyses

The notebook includes:

- descriptive statistics;
- quality-control checks;
- grouped summaries;
- Welch independent-sample t tests;
- Hedges' g standardized effect sizes;
- false-discovery-rate correction;
- cluster-robust ordinary least-squares regression;
- genotype × metabolism × stress interaction modelling;
- Spearman correlation;
- principal-component analysis;
- nonlinear four-parameter logistic dose-response modelling;
- CRISPR differential-dependency analysis;
- random-forest classification;
- stratified cross-validation;
- ROC-AUC;
- average precision;
- Brier score;
- permutation feature importance.

---

# PARP-inhibitor simulation

A synthetic olaparib dose-response experiment models four conditions:

```text
HR proficient + control metabolism
BRCA2 deficient + control metabolism
HR proficient + ETC impairment
BRCA2 deficient + ETC impairment
```

A four-parameter logistic model is fitted to estimate synthetic IC50 values.

The purpose is to test whether a metabolic perturbation can modify the depth of a DNA-repair vulnerability.

The absolute IC50 values are **illustrative synthetic values**, not experimental measurements copied from the cited studies.

---

# CRISPR dependency screen

The repository includes a synthetic CRISPR screen containing approximately 1,000 background genes together with biologically relevant candidates including:

- `POLQ`
- `PARP1`
- `ATR`
- `CHEK1`
- `RRM1`
- `RRM2`
- `DHODH`
- `MRE11`
- `RAD51`
- `BRCA1`
- `BRCA2`
- `SLC1A3`
- `GOT1`

The simulated analysis illustrates two important classes of genetic interaction.

### Selective dependencies

Genes whose loss is more detrimental in HR-deficient cells, for example:

```text
POLQ
PARP1
ATR
CHEK1
```

### Potential suppressors

Genes whose perturbation can partly suppress a pathological phenotype, illustrated by the relationship between BRCA2 deficiency and MRE11-mediated stalled-fork degradation.

The CRISPR module includes:

- differential gene-effect estimation;
- Welch tests;
- FDR correction;
- volcano plotting;
- candidate-gene annotation.

---

# Integrated stress-state analysis

The PCA section asks whether multiple molecular measurements jointly define cellular states such as:

```text
Homeostasis
    ↓
Adaptive stress tolerance
    ↓
Vulnerability
    ↓
Replication catastrophe
```

Features include metabolism, nucleotide availability, replication-fork behaviour, DNA repair, DNA damage, micronuclei, DNA synthesis, and viability.

PCA is used as an exploratory systems-level visualization rather than as evidence of causality.

---

# Machine-learning model

A random-forest classifier predicts replication catastrophe from **upstream variables only**.

### Inputs

- HR status
- metabolic condition
- replication-stress level
- OCR
- ATP
- aspartate
- nucleotide-pool index

### Intentionally excluded

Downstream markers such as:

- γH2AX
- micronuclei
- fork-protection ratio
- viability

are excluded from the predictive model to reduce circularity.

The objective is to ask whether a stressed cell can be identified as approaching catastrophic failure before overt downstream damage becomes dominant.

---

# Key interpretation

The central mechanistic implication of the framework is:

> **Genome-maintenance capacity is a conditional physiological state rather than a property determined by DNA-repair genotype alone.**

A cell may tolerate a genome-maintenance defect while metabolic buffering capacity remains sufficient. However, simultaneous loss of metabolic, biosynthetic, or replication-stress buffers may push the same cell across a threshold into irreversible genome instability.

This suggests a general model:

```text
Cancer-selective vulnerability
=
tumour-specific stress
+
loss of dominant stress buffer
-
normal-cell recovery capacity
```

The framework therefore predicts that mechanistically defined vulnerabilities may arise from combinations such as:

```text
HR deficiency
+
metabolic restriction
+
replication-stress inhibition
→
replication catastrophe
```

while selective rescue experiments can distinguish causal mechanisms.

---

# Literature benchmarking

Simulation assumptions are informed by peer-reviewed primary studies indexed in PubMed.

## Replication-fork dynamics

**Conti C, et al.** Replication fork velocities at adjacent replication origins are coordinately modified during DNA replication in human cells. *Molecular Biology of the Cell*. 2007.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/17522385/

---

## Replication stress and fork velocity

**Maya-Mendoza A, et al.** High speed of fork progression induces DNA replication stress and genomic instability. *Nature*. 2018.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/29950726/

---

## BRCA2-mediated stalled-fork protection

**Schlacher K, et al.** Double-strand break repair-independent role for BRCA2 in blocking stalled replication fork degradation by MRE11. *Cell*. 2011.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/21565612/

---

## PARP–BRCA synthetic lethality

**Bryant HE, et al.** Specific killing of BRCA2-deficient tumours with inhibitors of poly(ADP-ribose) polymerase. *Nature*. 2005.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/15829966/

**Farmer H, et al.** Targeting the DNA repair defect in BRCA mutant cells as a therapeutic strategy. *Nature*. 2005.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/15829967/

---

## POLQ dependency in homologous-recombination deficiency

**Ceccaldi R, et al.** Homologous-recombination-deficient tumours are dependent on Polθ-mediated repair. *Nature*. 2015.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/25642963/

**Mateos-Gomez PA, et al.** Mammalian polymerase θ promotes alternative NHEJ and suppresses recombination. *Nature*. 2015.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/25642960/

---

## Mitochondrial respiration and aspartate synthesis

**Birsoy K, et al.** An essential role of the mitochondrial electron transport chain in cell proliferation is to enable aspartate synthesis. *Cell*. 2015.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/26232224/

**Sullivan LB, et al.** Supporting aspartate biosynthesis is an essential function of respiration in proliferating cells. *Cell*. 2015.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/26232225/

---

## Aspartate limitation

**Garcia-Bermudez J, et al.** Aspartate is a limiting metabolite for cancer cell proliferation under hypoxia and in tumours. *Nature Cell Biology*. 2018.

PubMed:  
https://pubmed.ncbi.nlm.nih.gov/29941933/

---

# Important note on simulated data

All datasets in this repository are **synthetic**.

The cited literature is used to define:

- plausible biological ranges;
- expected directions of effect;
- experimentally established pathway relationships;
- qualitative interaction structures.

The simulations are **not digitised reproductions of published datasets**, and the generated numerical values should not be presented as measured results from the cited publications.

Statistical significance obtained from synthetic data reflects the data-generating process and therefore has **no independent biological evidentiary value**.

The appropriate uses of this repository are:

- study-design development;
- computational workflow prototyping;
- statistical-method testing;
- visualization development;
- hypothesis generation;
- power-analysis development;
- grant and research-proposal planning;
- training and teaching.

---

# Installation

Clone the repository:

```bash
git clone https://github.com/mpetalcorin/Metabolic_Control_Genome_Stability_Analysis.git
cd Metabolic_Control_Genome_Stability_Analysis
```

Create a Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the main dependencies:

```bash
pip install \
    numpy \
    pandas \
    scipy \
    matplotlib \
    statsmodels \
    scikit-learn \
    jupyter \
    nbformat \
    nbclient
```

Launch Jupyter:

```bash
jupyter notebook
```

Then open:

```text
Metabolic_Control_Genome_Stability_Synthetic_Analysis.ipynb
```

---

# Running the notebook

The notebook creates directories automatically:

```text
data/simulated/
outputs/figures/
outputs/tables/
```

Run all cells from top to bottom.

A fixed random seed is used for reproducibility:

```python
RNG = np.random.default_rng(42)
```

Because the datasets are synthetic, rerunning with the same random seed should reproduce the same simulation structure.

---

# Replacing the simulation with experimental data

The workflow was deliberately structured so that synthetic data can later be replaced by real measurements.

Potential experimental inputs include:

### DNA-replication assays

- DNA-fibre fork velocity
- origin firing
- fork restart
- stalled-fork degradation

### Genome-stability assays

- γH2AX
- 53BP1
- RAD51 foci
- micronuclei
- chromosome abnormalities

### Metabolic assays

- Seahorse OCR/ECAR
- ATP
- NAD+/NADH
- metabolomics
- aspartate
- nucleotide pools
- isotope tracing

### Functional genomics

- CRISPR knockout
- CRISPRi
- CRISPRa
- Perturb-seq
- genetic-interaction screening

### Disease-relevant models

- isogenic cell lines
- patient-derived organoids
- tumour spheroids
- xenografts
- matched tumour/normal systems

---

# Proposed experimental programme

## Aim 1

Define how cellular bioenergetic state regulates DNA replication and repair.

## Aim 2

Determine metabolic determinants of replication-stress tolerance.

## Aim 3

Map stress-buffering networks using functional genomics.

## Aim 4

Develop interpretable quantitative models of cellular stress-state transitions.

---

# Potential future extensions

Planned extensions could include:

- mitochondrial membrane potential;
- NAD+/NADH and NADP+/NADPH modelling;
- ROS and glutathione redox state;
- dNTP species individually;
- isotope-resolved metabolic flux analysis;
- ATR/CHK1/WEE1 perturbation;
- replication timing;
- single-cell transcriptomics;
- single-cell ATAC-seq;
- proteomics and phosphoproteomics;
- metabolomics;
- CRISPR × drug interaction screens;
- patient-derived organoid validation;
- normal-cell toxicity controls;
- Bayesian causal modelling;
- longitudinal state-space models;
- multimodal representation learning;
- explainable neural networks;
- uncertainty calibration;
- external validation across independent datasets.

---

# Research significance

The broader aim is to move beyond a purely gene-centric description of genome instability.

The working model is that DNA-repair systems operate within a changing physiological environment, and their functional capacity is therefore determined jointly by:

```text
genotype
+
metabolic state
+
replication demand
+
stress-buffering capacity
+
repair-pathway availability
```

Understanding these interactions may reveal why genetically similar cells can respond very differently to replication stress and why some tumours acquire strong metabolic dependencies as they evolve DNA-repair defects.

---

# Graphical overview

The repository includes a white-background graphical summary:

```text
outputs/figures/Metabolic_Control_Genome_Stability_Overview.png
```

It illustrates the proposed relationship among:

- mitochondrial respiration;
- ATP;
- aspartate;
- nucleotide availability;
- DNA-replication-fork speed;
- fork protection;
- RAD51-mediated homologous recombination;
- DNA damage;
- micronuclei;
- viability;
- replication catastrophe.

---

# Reproducibility

The project follows several reproducibility principles:

- fixed random seed;
- explicit simulation assumptions;
- separation of source literature from simulated values;
- automated output directories;
- programmatic generation of figures and tables;
- FDR correction for multiple testing;
- cross-validation of predictive models;
- interpretable feature-importance analysis;
- no manual modification of generated numerical results.

---

# Disclaimer

This repository is a **research and educational prototype**.

It does not contain clinical data and should not be used for clinical decision-making.

Synthetic drug-response values, CRISPR gene-effect scores, metabolic measurements, and machine-learning performance metrics are illustrative.

Any biological or therapeutic conclusion must be validated experimentally using appropriately powered, independently replicated studies.

---

# Author

**Mark I. R. Petalcorin**

Molecular Biology | Biochemistry | Genome Stability | DNA Repair | Cancer Metabolism | Mitochondrial Bioenergetics | AI/ML for Biomedical Research

GitHub:  
https://github.com/mpetalcorin

Google Scholar:  
https://scholar.google.co.uk/citations?user=7Ic1ymIAAAAJ

LinkedIn:  
https://linkedin.com/in/mark-petalcorin-77662363

Website:  
https://a-aidea.com

---

# Repository

https://github.com/mpetalcorin/Metabolic_Control_Genome_Stability_Analysis

---

## Citation

Petalcorin, M.I.R. (2026). https://github.com/mpetalcorin/Metabolic_Control_Genome_Stability_Analysis

---

## License
MIT

