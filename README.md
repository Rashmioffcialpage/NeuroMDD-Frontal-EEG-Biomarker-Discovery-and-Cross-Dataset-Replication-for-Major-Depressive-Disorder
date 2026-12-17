# NeuroMDD

**Frontal EEG Biomarker Discovery and Cross-Dataset Replication for Major Depressive Disorder**

[![Paper](https://img.shields.io/badge/arXiv-2612.26612-b31b1b.svg)](https://arxiv.org/abs/2612.26612)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/status-research%20code-blue.svg)](#research-status-and-responsible-use)

**Authors:** [Rashmi Thimmaraju](https://github.com/Rashmioffcialpage) and Abla Bedoui, Ph.D.  
**Affiliation:** Long Island University, USA  
**Paper:** [arXiv:2612.26612](https://arxiv.org/abs/2612.26612)

## Overview

NeuroMDD is a reproducibility-oriented research framework for evaluating frontal electroencephalography (EEG) biomarkers associated with major depressive disorder (MDD). The project explicitly separates four forms of evidence that are often conflated in EEG biomarker research:

1. statistical group-level association;
2. within-recording temporal stability;
3. independent cross-dataset association replication; and
4. individual-level predictive performance.

The study uses MODMA for biomarker discovery, temporal stability analysis, and machine-learning evaluation, and uses the independent NEMAR `nm000114` cohort for association-level replication of selected frontal beta-power findings.

> NeuroMDD is a research framework, not a clinically validated diagnostic system. Its outputs must not be used for individual diagnosis or treatment decisions.

## Research Questions

- Which frontal EEG features differ between participants with MDD and healthy controls after multiple-comparison correction?
- Are selected measurements consistent across chronological segments of the same EEG recording?
- Do selected frontal beta-power associations reproduce in an independently acquired cohort?
- Does an all-feature model classify previously unseen participants better than expected under a participant-label permutation null?

## Study Design

```mermaid
flowchart TD
    A[MODMA frontal EEG] --> B[Preprocessing]
    B --> C[58 participant-level features]
    C --> D[Biomarker discovery + BH-FDR]
    C --> E[Temporal stability]
    C --> F[Nested-CV classification]
    D --> G[Selected beta-power biomarkers]
    G --> H[Independent NEMAR replication]
    F --> I[1,000 label permutations]
    H --> J[Cross-dataset evidence synthesis]
    I --> J
```

## Datasets

| Dataset | Role | Participants | EEG coverage |
|---|---|---:|---|
| MODMA | Discovery, stability, and ML evaluation | 54: 26 MDD, 28 healthy controls | Fp1, Fpz, Fp2; 250 Hz |
| NEMAR `nm000114` v1.0.0 | Independent association-level replication | 56: 29 MDD, 27 healthy controls | Selected shared frontal electrodes |

The raw EEG recordings are **not redistributed in this repository**. Researchers must obtain them from the original providers and follow their respective access and data-use requirements.

## Analytical Pipeline

### 1. EEG preprocessing

- Decode the stored signal representation and convert it to floating-point values.
- Subtract the channel-wise median to remove constant offsets.
- Apply a 50 Hz notch filter with `Q = 30`.
- Apply fourth-order Butterworth high-pass and low-pass filters at 1 Hz and 45 Hz.
- Use forward-backward filtering to avoid phase distortion.
- Divide recordings into non-overlapping 10-second epochs.
- Keep participant identity as the unit of statistical inference.

### 2. Feature extraction

The MODMA analysis produces 58 participant-level EEG features from Fp1, Fpz, and Fp2. The representation includes spectral, peak, asymmetry, coherence, entropy, complexity, and nonlinear measurements.

### 3. Biomarker discovery

- Compare MDD and healthy-control groups at the participant level.
- Correct the feature-family tests using Benjamini-Hochberg false discovery rate control.
- Conduct exploratory covariate-adjusted sensitivity analyses for selected findings.

### 4. Temporal stability

- Compare feature measurements across early, middle, and late recording segments.
- Use absolute-agreement intraclass correlation coefficients.
- Interpret this as within-recording stability, not longitudinal test-retest reliability.

### 5. Independent replication

- Test prespecified frontal beta-power targets in NEMAR.
- Evaluate directional agreement and multiple-comparison-corrected statistical evidence.
- Treat this as association-level replication, not external validation of a MODMA-trained classifier.

### 6. Machine-learning evaluation

- L2-regularized logistic regression using all 58 MODMA features.
- Repeated nested cross-validation with participant-level separation.
- Hyperparameter selection performed only within training data.
- 1,000 participant-label permutations repeat the full evaluation procedure.
- Primary metric: balanced accuracy.
- Secondary metric: ROC AUC.

## Main Findings

- Seven MODMA EEG biomarkers survived Benjamini-Hochberg FDR correction.
- Frontal absolute beta-band power was elevated in the MDD group.
- Selected Fp1 and Fp2 beta-power associations reproduced in direction and remained significant after multiple-comparison correction in NEMAR.
- The primary all-feature classifier achieved mean balanced accuracy of **58.2%** with empirical **p = 0.0949**, which was not statistically significant.
- The secondary mean ROC AUC was **0.6272** with nominal **p = 0.0490**.

The results support continued investigation of frontal beta-power associations while showing that replicated group-level biomarkers do not automatically yield reliable individual-level diagnostic prediction.

## Repository Structure

```text
NeuroMDD/
├── README.md
├── CITATION.cff
├── .gitignore
├── docs/
│   └── DATA_ACCESS.md
├── paper/
│   └── NeuroMDD_arXiv_2612.26612v1.pdf
├── results/
│   ├── figures/
│   └── tables/
```

## Installation

After the environment files are finalized from the original analysis environment:

```bash
git clone https://github.com/Rashmioffcialpage/NeuroMDD-Frontal-EEG-Biomarker-Discovery-and-Cross-Dataset-Replication-for-Major-Depressive-Disorder.git
cd NeuroMDD-Frontal-EEG-Biomarker-Discovery-and-Cross-Dataset-Replication-for-Major-Depressive-Disorder
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Data Setup

1. Request or download MODMA from its official provider under the provider's conditions.
2. Obtain NEMAR dataset `nm000114`, version 1.0.0, from NEMAR.
3. Keep all raw and participant-level files outside Git history.
4. Configure local paths using ignored environment variables or local configuration files.
5. Do not commit names, clinical identifiers, raw EEG files, access credentials, or provider-restricted metadata.

See [`docs/DATA_ACCESS.md`](docs/DATA_ACCESS.md) for dataset access and handling guidance.

## Reproducing the Analysis

Once the original scripts and environment have been added, the intended top-level workflow is:

```bash
python scripts/run_modma_pipeline.py --config configs/modma.yaml
python scripts/run_nemar_replication.py --config configs/nemar.yaml
python scripts/reproduce_paper_results.py
pytest -q
```

The reproduction script should regenerate all public, non-identifiable result tables and figures used in the paper from locally obtained datasets.

## Research Status and Responsible Use

- This repository supports research reproducibility.
- The results are preliminary biomarker evidence from relatively small cohorts.
- The study does not establish a clinically deployable MDD classifier.
- NEMAR analysis replicates selected associations; it does not externally validate the MODMA-trained classifier.
- Users are responsible for complying with all original dataset licenses, ethics requirements, and data-use agreements.
  
## Code Availability and Implementation Status

This repository currently provides the research paper, methodological
documentation, aggregate results, tables, and figures associated with the
NeuroMDD study.

The original analysis was developed through an iterative research workflow.
The existing development notebook is therefore not presented as the official
reproducible implementation. A cleaned and modular research pipeline is being
prepared for a future release.

The planned implementation will include:

- EEG preprocessing and quality-control procedures
- Extraction of the 58 prespecified EEG features
- Participant-level MODMA statistical analysis
- Temporal stability analysis
- Cross-dataset replication using NEMAR
- Leakage-controlled nested cross-validation
- Final 1,000-permutation significance test
- Reproduction of the reported tables and figures

The released implementation will remove private file paths, Google Drive
recovery cells, exploratory code, and dataset-specific local configuration.
Configuration templates and environment requirements will be provided so that
authorized users can reproduce the analyses with locally obtained datasets.

### Current Release

The current release includes:

- Research manuscript
- Methodological and data-access documentation
- Aggregate statistical results
- Publication-ready tables and figures
- Citation metadata

### Planned Code Release

The forthcoming code release is intended to provide:

- Modular Python scripts or clearly structured notebooks
- A reproducible environment specification
- Command-line or documented execution instructions
- Configuration examples without private paths
- Fixed random seeds and versioned analysis parameters
- Automated generation of aggregate results and manuscript figures
- Basic validation tests for key pipeline stages

Raw EEG recordings, restricted participant information, and other
dataset-controlled materials are not distributed through this repository.
Researchers must obtain the source datasets through their respective access
procedures.

> **Research-use notice:** NeuroMDD is a research project. Its findings and
> computational methods are not intended for clinical diagnosis, treatment,
> or individual medical decision-making.
 

## Paper

R. Thimmaraju and A. Bedoui, **“NeuroMDD: Frontal EEG Biomarker Discovery and Cross-Dataset Replication for Major Depressive Disorder,”** arXiv:2612.26612, 2026.

The paper PDF is available at [`paper/NeuroMDD_arXiv_2612.26612v1.pdf`](paper/NeuroMDD_arXiv_2612.26612v1.pdf).

```bibtex
@misc{thimmaraju2026neuromdd,
  title        = {NeuroMDD: Frontal EEG Biomarker Discovery and Cross-Dataset Replication for Major Depressive Disorder},
  author       = {Thimmaraju, Rashmi and Bedoui, Abla},
  year         = {2026},
  eprint       = {2612.26612},
  archivePrefix= {arXiv},
  primaryClass = {cs.LG},
  url          = {https://arxiv.org/abs/2612.26612}
}
```

## Citation

If this work supports your research, please cite the paper using the BibTeX above or the repository's [`CITATION.cff`](CITATION.cff) file.

## Contact

**Rashmi Thimmaraju**  
M.S. Artificial Intelligence, Long Island University  
[GitHub](https://github.com/Rashmioffcialpage) · [LinkedIn](https://www.linkedin.com/in/rashmi71269) · [arXiv](https://arxiv.org/abs/2612.26612)

## License

Add a software license only after confirming that all code is yours to release and that the selected license is compatible with dataset-provider requirements. The paper and third-party datasets may have separate terms and are not automatically covered by the software license.
