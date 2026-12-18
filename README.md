# PLS vs PCR

**Partial Least Squares regression: method, implementation and comparison with Principal Component Regression.**

Short research project for the *Automatic Model Selection* course (M2, AMSE, Aix-Marseille Université, 2026), by Hamza Boukhatem and Dario Marcolin.

📄 **[Read the report (PDF, 5 pages)](PLS_vs_PCR_report.pdf)** · 📓 **[Simulation notebook](PLS_vs_PCR_empirical_example.ipynb)**

## What the project covers

When predictors are strongly correlated, or when there are more predictors than observations ($p > n$), ordinary least squares becomes unstable or cannot be computed. Both PLS and PCR solve this by regressing $y$ on a few components built from the predictors. They differ in how the components are built:

- **PCR** keeps the directions of maximal variance of $X$, without looking at $y$ (unsupervised);
- **PLS** keeps directions with high covariance with $y$ (supervised).

The report explains the intuition behind PLS, derives the algorithm step by step (weights, components, loadings, deflation, and the mapping back to the original predictors), and compares the two methods on simulated data.

## Simulation study

Both methods are implemented **from scratch in NumPy** (PCA via the eigendecomposition of $X^\top X$, PLS following the deflation algorithm) and checked against scikit-learn (`PLSRegression`, `PCA` + `LinearRegression`): predictions agree up to numerical precision.

The design uses 10 predictors in two correlated blocks, one with high variance and one with low variance, and two scenarios:

- **Scenario A:** $y$ depends only on the *low-variance* block;
- **Scenario B:** $y$ depends only on the *high-variance* block.

Each scenario is replicated 200 times ($n_{train} = 40$, $n_{test} = 5000$), with the number of components $M$ chosen by 5-fold cross-validation.

![Test MSE against the number of components](report/figures/mse_vs_M.png)

| | Scenario A: $M$ (CV) | Scenario A: test MSE | Scenario B: $M$ (CV) | Scenario B: test MSE |
|---|---|---|---|---|
| OLS | 10 | 1.369 | 10 | 1.369 |
| PCR | 7.5 | 1.340 | 3.4 | 1.190 |
| PLS | 4.8 | 1.315 | 1.6 | 1.169 |

**Main finding:** the two methods reach a similar minimum test error, but PLS needs far fewer components, especially when $y$ depends on the low-variance directions of $X$ (where PCR needs six components before its error drops). When the signal lies in the high-variance directions, PLS has no real advantage.

## Repository structure

```
├── PLS_vs_PCR_report.pdf               # final report (5 pages)
├── PLS_vs_PCR_empirical_example.ipynb  # simulation study (code + figures + results)
├── report/                             # LaTeX source of the report
│   ├── main.tex, preamble.tex, references.bib
│   ├── sections/                       # one file per section
│   └── figures/                        # figures used in the report
├── pyproject.toml, uv.lock             # Python environment (uv)
```

## Reproduce

The environment is managed with [uv](https://docs.astral.sh/uv/) (Python ≥ 3.13):

```bash
git clone https://github.com/dario-marcolin/PLS-vs-PCR.git
cd PLS-vs-PCR
uv sync
uv run --with jupyter jupyter lab PLS_vs_PCR_empirical_example.ipynb
```

The notebook uses a fixed seed (42) and runs in about 20 seconds; it reproduces the table above exactly.

To rebuild the report: `cd report && latexmk -pdf main.tex` (requires a LaTeX distribution with `algorithm2e`).

## References

- James, G., Witten, D., Hastie, T. and Tibshirani, R. (2021). *An Introduction to Statistical Learning*, 2nd ed., Springer. Section 6.3.
- Sanchez, G. Partial least squares regression (part I). Lecture slides, *Predictive Modeling & Statistical Learning*.

## AI usage

An AI assistant (Claude) was used to clarify some theoretical concepts, to prepare some parts of the code, and to shorten and edit the report text to meet the five-page limit. The content, methods and results are our own, and all AI-assisted material was reviewed by the authors.
