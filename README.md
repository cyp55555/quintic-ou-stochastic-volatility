# Quintic Ornstein–Uhlenbeck Stochastic Volatility
**SPX/VIX derivatives pricing, joint calibration results and volatility smile analysis**

Academic quantitative finance research project — Cyprien Yek-Hong NGO, May 2025.

## Project materials

| Document | Description |
|---|---|
| [Research report (PDF)](Research_Report_Cyprien_NGO.pdf) | 32-page academic report (French): model formulation, derivation and numerical pricing methods, analysis of calibration results. |
| [Research presentation (PDF)](Research_Presentation_Cyprien_NGO.pdf) | 42-slide presentation (French): model, variance reduction, SPX/VIX pricing and multi-maturity smile results. |
| [Original research paper (arXiv)](https://arxiv.org/abs/2212.10917) · [SSRN](https://ssrn.com/abstract=4308677) | Eduardo Abi Jaber, Camille Illand and Shaun (Xiaoyuan) Li, *The quintic Ornstein-Uhlenbeck volatility model that jointly calibrates SPX & VIX smiles* (2022, revised 2023). |
| [Original Python notebook (Google Colab)](https://colab.research.google.com/drive/14nh9civ_wgQv283eshBWnr146w7Xsbi5) | Companion implementation provided by the paper's authors. |

## Research objective

Understand how a tractable, one-factor Markovian stochastic volatility model can describe SPX and VIX option smiles jointly, and how its forward variance specification and mean-reversion parameters affect the implied volatility term structure.

## Areas studied

- **Stochastic volatility:** quintic polynomial of a fast mean-reverting Ornstein–Uhlenbeck Gaussian factor; asset–volatility correlation and roughness-related parameter H.
- **SPX option pricing:** Monte Carlo simulation, antithetic variates and control variates; implied volatility inversion and pricing confidence intervals.
- **VIX derivatives pricing:** Gaussian quadrature for futures and options using the conditional forward variance representation.
- **Joint SPX/VIX calibration results:** reproduction and visual analysis of the authors' reported smiles using pre-calibrated parameters, across multiple strikes and maturities.
- **Forward variance modelling:** comparison of spline-interpolated and parametric input curves, as well as constant and time-dependent H specifications.

## Key findings from the reproduction

The reported results illustrate the model's ability to generate negative SPX skew and positive VIX skew across maturities. The time-dependent parameter specification offers a more flexible fit across the term structure. The final set of illustrations covers six SPX maturities (11–424 days) and six VIX maturities (9–149 days).

## Scope and attribution

This is an academic study and reproduction of the published model/results, not the original research paper or an independent calibration from raw market quotes. The original authors supplied the companion notebook and calibrated model parameters; the underlying option quote database was not available in that notebook. The report and presentation document my analysis, execution and interpretation of the supplied implementation. The research paper and notebook are linked to their original sources rather than redistributed here. No empirical out-of-sample volatility forecasting performance is claimed.

