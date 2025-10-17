Voici la traduction anglaise du fichier `README.md` pour votre projet.

---

# 📈 S\&P 500 Volatility Analysis and Forecasting (2000-2025)

## 🎯 Project Goal

This project aims to model the **conditional volatility** of daily S\&P 500 ($\text{GSPC}$) returns over the 2000-2025 period, utilizing the **$\text{GARCH}$ family of models** (Generalized Autoregressive Conditional Heteroskedasticity).

The primary objective is to find the most **parsimonious** and **statistically valid** model to capture **volatility clustering** and the **leverage effect** in the data.

## 🛠️ Technology Stack

* **Language:** Python
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `yfinance`, `statsmodels`, **`arch`** (for $\text{GARCH}$ modeling).

***

## 📊 1. Data Preparation and Analysis

### A. Data Overview

* **Source:** Yahoo Finance (`yfinance`) for the `^GSPC` ticker (S\&P 500).
* **Period:** January 1, 2000, to January 1, 2025 (approx. 6289 observations).
* **Return Calculation:** **Logarithmic returns** ($r_t = \log(P_t / P_{t-1})$) were used to ensure stationarity and better statistical properties.

### B. $\text{GARCH}$ Pre-conditions Check

| Test | Plot / Statistic | Result | Conclusion |
| :--- | :--- | :--- | :--- |
| **Constant Mean** | ACF/PACF of returns ($r_t$) | Not significant after Lag 0. | The Mean Model is a constant ($\mu$) (White Noise). |
| **Heteroskedasticity** | ACF/PACF of squared returns ($r_t^2$) | **ACF is highly significant** and persistent over 100 lags. | The $\text{ARCH}$ effect (volatility clustering) is **verified**. A $\text{GARCH}$ model is necessary. |

***

## 2. Modeling and Diagnostics (Sequential Failures)

We explored several $\text{GARCH}$ and $\text{EGARCH}$ specifications, using the **Maximum Likelihood Estimation (MLE)** method.

### A. Standard $\text{GARCH}$ Models (Failure)

Multiple orders were tested (including $\text{GARCH}(2, 2)$ and $\text{GARCH}(2, 5)$).

| Model Tested | Distribution | Best $\text{AIC}$ | $\hat{z}_t^2$ Validation | Primary Issue |
| :--- | :--- | :--- | :--- | :--- |
| **$\text{GARCH}(2, 2)$** | Normal | $17312.6$ | Failed (Significant ACF) | Symmetry and thin tails. |
| **$\text{GARCH}(2, 5)$** | $t$-Student | Minimum AIC | Failed ($\mathbf{\text{ARCH-LM P-value} = 0.000}$) | Failed to capture asymmetry. Over-specification of $q$ (non-significant coefficients). |

**Conclusion of Failure:** The standard $\text{GARCH}$ model is misspecified because it fails to account for the **leverage effect** (asymmetry) and the **excess kurtosis** of the financial returns.

### B. $\text{EGARCH}$ Model (The Paradox)

Estimating an $\text{EGARCH}$ model (specifically $\text{EGARCH}(2, 1)$) with a $t$-Student distribution yielded a paradoxical result:

| Diagnostic | Result | Interpretation |
| :--- | :--- | :--- |
| **$\text{ARCH-LM}$ Test** | $\mathbf{\text{P-value} = 0.557}$ | $H_0$ is **NOT rejected**. Residual autocorrelation is **eliminated**. |
| **ACF/PACF of $\hat{z}_t^2$** | All bars are non-significant. | The model visually captured all volatility dependence. |
| **Coefficient Significance** | $\gamma_1, \alpha, \beta$ are **all non-significant**. | The model is **numerically unstable** and statistically invalid. |

**Recommended Next Step:** Simplify the model from $\text{EGARCH}(2, 1)$ to the most parsimonious model: **$\mathbf{\text{EGARCH}(1, 1)}$ with $t$-Student distribution**. This model has fewer parameters and should stabilize the coefficient significance while maintaining the excellent residual diagnostics.

***

## 3. Key Findings and Perspectives

1.  **Necessity of $t$-Student:** The estimated degree of freedom ($\nu$) parameter is consistently low (around 2.05 to 2.57), confirming the presence of **extremely fat tails** (leptokurtosis) in the returns. The Normal distribution is unsuitable.
2.  **Importance of Asymmetry:** The $\text{GARCH}$ model failed where the $\text{EGARCH}$ model succeeded (in residual diagnostics), highlighting that the **leverage effect is a key driver** of the S\&P 500's volatility dynamics.
3.  **Final Model Candidate:** Despite the instability of the $\text{EGARCH}(2, 2)$ estimation, the successful residual diagnostics prove that the **$\text{EGARCH}$ structure with $t$-Student distribution** is the correct path.

This project illustrates that volatility modeling requires balancing model complexity ($p$ and $q$ orders) with the correct specification of the error distribution and structural form (symmetric vs. asymmetric).

That model is not perfect and can be enhanced but illustrate the use of the GARCH Model