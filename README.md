# FX-Hedging-Stochastic-Programming
IFT6512 - Chance-constrained FX Hedging Optimization Project

## Project Overview

The goal of the project is to determine the optimal proportions of foreign currency obligations to hedge using forward contracts through chance-constrained programming. We consider a Canadian firm with known USD and EUR payment obligations due in three months. At the decision date, the firm must choose its proportions to hedge for each currency, which remain fixed until settlement. We study the effect of varying transaction costs, compare with reference solutions and perform Monte Carlo simulations and a historical backtest to evaluate the model's performance.

## Mathematical Model

The problem can be formulated as follows:

$$
\begin{aligned}
\min_{\mathbf{x}} \quad
& \mathbb{E}\left[C(\mathbf{x},\mathbf{S}(\boldsymbol{\xi}))\right] \\
\text{s.t.} \quad
& \mathbb{P}\left[C(\mathbf{x},\mathbf{S}(\boldsymbol{\xi})) \leq B\right] \geq 1-\alpha \\
& 0 \leq x_{\mathrm{USD}}, x_{\mathrm{EUR}} \leq 1
\end{aligned}
$$

where,
- $\mathbf{x}$: hedging proportions for USD and EUR obligations
- $C(\mathbf{x},\mathbf{S})$: Total CAD payment
- $B$: Predetermined CAD budget
- $\alpha$: Maximum acceptable probability of exceeding the budget, set to 5\%

## Data

The historical exchange-rate and interest-rate datasets used in the project are available in the [data](./data) folder of this repository. Exchange-rate data were obtained from the Bank of Canada. Interest-rate data were obtained from the Bank of Canada, the Federal Reserve of St. Louis (FRED) and the Deutsche Bundesbank. The data sets cover the common period from January 2017 trough July 2026.

## Implementation

Python is the programming language used for this project. NumPy and pandas libraries were used for numerical calculations and large dataset manipulation. CVXPY library was used for the formulation of convex optimization problems, in which the solver Clarabel was used to solve the optimal hedging proportions. Under the Gaussian assumption, the chance constraint is reformulated as a deterministic second-order cone constraint (SOCP). Finally, Matplotlib was used for graphs.

After having imported the files in the [data](./data) folder of this repository, the data is cleaned and we construct the two relevant dataframes for the project:
`financial_data` and `fx_changes`.

Estimates for the mean vector and covariance matrix of historical three-month exchange-rate changes are computed using `fx_changes`. Theoretical forward rates are computed using covered interest parity in `financial_data`.

Clarabel is used for the base case of null transaction costs. Transaction cost sensitivity analysis is performed after to study linear and quadratic transaction costs. The model is compared with CVaR-constrained hedging, minimal variance hedging and the expected value solution.

A Monte Carlo simulation is performed afterwards. The budget-exceedance frequencies are studied under Gaussian and Student's $t$ distribution.

Finally, the model is tested across different historical dates to evaluate its performance.

## How to Run

1. Open the project's .ipynb notebook in Google Colab.
2. Ensure the required Python libraries are installed (numpy, pandas, matplotlib, scipy, cvxpy).
3. Run the notebook by selecting "Run all".
4. The required datasets are automatically imported from this GitHub repository.
5. The notebook produces optimal hedging proportions, transaction-cost sensitivity analyses, benchmark comparisons , Monte Carlo simulations and historical backtesting.

The .ipynb is available [here](./FX_Hedging_Optimization.ipynb)

Click below to open the project directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lucaspatenaude02/FX-Hedging-Stochastic-Programming/blob/main/FX_Hedging_Optimization.ipynb)


## Project Report

For a detailed discussion on the project, as well as academic references, please consult the [final report](./Projet_Final_Rapport_Final_IFT6512.pdf).

## Figures and Tables
- Figures 1 and 2 are in the "Resolution using Clarabel, an interior point solver for conic programs" section in the notebook.
- Figure 3 is in the "Monte Carlo Simulation" section in the notebook.
- Figure 4 is in the "CVaR Optimization" section in the notebook.
- Table 1 is in the "Historical Backtesting" section in the notebook.




