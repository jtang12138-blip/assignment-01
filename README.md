# Assignment 01 — Student Performance: Proposal and Data Inspection

Tang Jing · CISC7204 · Individual preliminary project work

## Objective and research question
Which academic, family and social factors are associated with student academic performance? The proposal planned exploratory analysis and predictive modelling. The submitted implementation available here performs acquisition and initial inspection; it does not yet answer the proposed factor-ranking question.

## Implementation and actual results
The original notebook retrieves UCI Student Performance (ID 320), separates features/targets, and checks dimensions, types and missingness. Saved outputs show 649 Portuguese-language observations, 30 feature columns and three grade targets (G1/G2/G3); feature missing counts are zero. No fitted model, model metrics or finished analytical visualizations exist in the supplied assignment. Nothing is fabricated to fill that gap.

## Files
- Notebooks/UCI Student Performance.ipynb: all original code cells retained, installation logs and private paths removed.
- Reports/Assignment_01_Proposal.md: complete public text edition of the original proposal, with IDs removed; planned work remains labelled as planned.

## Data, attribution and permissions
Source: https://archive.ics.uci.edu/dataset/320/student+performance . Cite P. Cortez (2008), Student Performance [Dataset], UCI Machine Learning Repository, https://doi.org/10.24432/C5TG7T . Retrieve through ucimlrepo; no raw dataset is bundled. Consult the official dataset page for current terms. The secondary Kaggle reference in the proposal is not treated as a separate completed analysis.

## Reproduce
Install Python, open a terminal in the repository root, then run:
```bat
py -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m jupyterlab
```
Open the notebook and Run All Cells. Internet is required. Its first cell installs ucimlrepo as in the source; dependencies are also listed above.

## Limitations and learning
This is an honest showcase of proposal development and initial data inspection, not a completed predictive study. Earlier grades can leak information when predicting final grades. Only two Portuguese schools are represented. Demonstrated learning: defining a question, obtaining a documented dataset, separating targets from predictors and checking data readiness. Personal reflection should be reviewed by Tang Jing.
