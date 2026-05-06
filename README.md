# Langevin-MC-Variants: Bayesian Logistic Regression Sampling

This folder contains a practical notebook that studies Bayesian sparse logistic regression using Langevin-based samplers, with a focus on Moreau-Yosida and Bregman-Moreau variants.

## Contents

1. `LMC-LogisticRegression.ipynb`: Main notebook with data simulation, algorithm implementations, and comparative experiments.

## What This Notebook Covers

1. Problem setup for Bayesian logistic regression with sparsity-promoting priors.
2. Baseline Langevin Monte Carlo (LMC) in the smooth setting.
3. MYULA (Moreau-Yosida Unadjusted Langevin Algorithm) for non-smooth regularization.
4. BMUMLA (Bregman-Moreau Unadjusted Mirror Langevin Algorithm) with hypentropy mirror map.
5. Empirical comparison of convergence behavior and predictive performance.

## Environment and Dependencies

The notebook uses Python and common scientific packages:

1. `numpy`
2. `scipy`
3. `matplotlib`
4. `scikit-learn`

You can install them with:

```bash
pip install numpy scipy matplotlib scikit-learn
```

## How To Run

1. Open `LMC-LogisticRegression.ipynb` in Jupyter or VS Code Notebook editor.
2. Run cells from top to bottom.
3. Start with the import and data-generation sections, then execute algorithm sections for MYULA and BMUMLA.
4. Review generated plots for convergence and comparative behavior.

## Notes on Data Conventions

The notebook uses feature matrix orientation `(N, d)` in most sections (rows as samples, columns as features). Ensure shape consistency when modifying gradient and Hessian code.

## Credits and Acknowledgements

This notebook is inspired by the following works and teaching resources:

1. Tim Tsz-Kit Lau & Han Liu — [Bregman Proximal Langevin Monte Carlo via Bregman–Moreau Envelopes](https://proceedings.mlr.press/v162/lau22a/lau22a.pdf) 
2. Tim Lau's public tutorial notebook repository: https://github.com/timlautk/bregman_prox_langevin_mc/blob/main/notebook/sampling_bayesian_logistic_reg.ipynb
3. Anna Korba (ENSAE/CREST), [Sampling: From MCMC to Generative Modeling](https://akorba.github.io/Teaching.html)

If you use this notebook in a report, project, or publication, please cite the paper above and acknowledge the course inspiration.