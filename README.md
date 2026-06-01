# Time Series Analysis — Spring 2025

> Graduate-level coursework covering classical and modern time series methods, from AR/ARMA/ARIMA models to GARCH volatility modeling, Bayesian inference, and a full empirical midterm project on financial data.

**Course**: Time Series Analysis (Spring 2025)  
**Program**: MBA (Management & Economics), Graduate Institute  
**Student ID**: 312709045

---

## Repository Structure

```
25springTimeSeries/
├── 01_mixture_models_changepoint_detection/   # HW1 – Gaussian Mixture Models & Change-point Detection
├── 02_ar_model_order_estimation/              # HW2 – AR Models, PACF & AIC Order Selection
├── 03_arma_arima_unit_root/                   # HW3 – ARMA/ARIMA, EACF, ADF Unit-Root Test
├── 04_garch_volatility_real_data/             # HW4 – GARCH on Real Financial Return Data
├── 05_ar_garch_simulation_forecasting/        # HW5 – AR-GARCH Simulation & Multi-step Forecasting
├── 06_bayesian_ar_mcmc/                       # HW6 – Bayesian AR Estimation via MCMC
└── 07_midterm_project/                        # Midterm – Full Empirical Analysis (ARIMA + GARCH)
```

---

## Assignments Overview

### HW1 — Mixture Models & Change-point Detection
**Folder**: [`01_mixture_models_changepoint_detection/`](./01_mixture_models_changepoint_detection/)

- Simulated a piecewise-stationary process: N(0,1) for t=1–100, N(1,1) for t=101–200
- Fitted a single Gaussian and assessed goodness-of-fit
- Applied **Gaussian Mixture Models (GMM)** with known and unknown number of components
- Estimated the **unknown change-point** by treating it as a parameter (using the `ruptures` library)
- Bonus: Extended to an unknown number of change-points

**Key Skills**: GMM, EM algorithm, change-point detection, model selection

---

### HW2 — AR Model Order Estimation
**Folder**: [`02_ar_model_order_estimation/`](./02_ar_model_order_estimation/)

- Generated 500 data points from AR(3): `R(t) = 0.01 + 0.1R(t-1) – 0.1R(t-3) + a(t)`
- Plotted **ACF and PACF** to identify autocorrelation structure
- Estimated order using **PACF** cutoff and **AIC (Akaike Information Criterion)**
- Fitted the selected AR model and validated residuals with **Ljung-Box test**

**Key Skills**: AR processes, PACF, AIC model selection, residual diagnostics

---

### HW3 — ARMA / ARIMA & Unit-Root Tests
**Folder**: [`03_arma_arima_unit_root/`](./03_arma_arima_unit_root/)

- Generated 1000 data points from ARMA(1,2): `R(t) = 0.3 + 0.7R(t-1) + a(t) – 0.8a(t-1) + 0.1a(t-2)`
- Performed order identification via **Extended ACF (EACF)** table
- Estimated ARMA parameters via MLE
- Simulated **ARIMA(1,1,2)** and conducted **Augmented Dickey-Fuller (ADF) unit-root test**

**Key Skills**: ARMA/ARIMA, EACF, stationarity, ADF test, differencing

---

### HW4 — GARCH on Real Financial Data
**Folder**: [`04_garch_volatility_real_data/`](./04_garch_volatility_real_data/)

- Applied **GARCH(1,1)** to real-world financial return data
- Fitted mean equation using **AR(2)** structure
- Interpreted volatility persistence (`β ≈ 0.996`) and short-run variance dynamics
- Produced multi-step volatility forecasts with confidence bands

**Key Skills**: GARCH, volatility clustering, AR mean equations, financial forecasting

---

### HW5 — AR-GARCH Simulation & Forecasting
**Folder**: [`05_ar_garch_simulation_forecasting/`](./05_ar_garch_simulation_forecasting/)

- Simulated 200 observations from an **AR(2)-GARCH(1,1)** joint model
- Plotted ACF of `r_t`, `r_t²`, and `|r_t|` to reveal heteroskedasticity signatures
- Selected ARMA order via **AIC minimization** on simulated data
- Fit GARCH(1,1) on residuals and produced **10-step ahead forecasts** of returns and variance

**Key Skills**: Joint AR-GARCH simulation, ACF diagnostics, multi-step forecasting

---

### HW6 — Bayesian AR via MCMC
**Folder**: [`06_bayesian_ar_mcmc/`](./06_bayesian_ar_mcmc/)

- Implemented **Bayesian inference** for an AR model using Markov Chain Monte Carlo (MCMC)
- Used diffuse (non-informative) priors; compared posterior means to true parameter values
- Analysed the impact of **missing data segments** on posterior variance and coefficient shrinkage
- Showed that posterior estimates align with true values within expected sampling variability

**Key Skills**: Bayesian statistics, MCMC sampling, posterior analysis, missing data

---

### Midterm Project — Empirical Time Series Analysis
**Folder**: [`07_midterm_project/`](./07_midterm_project/)

A full end-to-end empirical project on two real financial datasets (3M stock & AAA bond yields).

**Part 1 — ARIMA on AAA Bond Yield**
- ADF unit-root test to confirm stationarity
- Auto-selected best ARIMA order using `auto_arima` → ARIMA(3,0,4)
- Coefficient estimation and significance tests
- Residual diagnostics: Ljung-Box test, ACF/PACF
- 5-step ahead point forecasts with confidence intervals

**Part 2 — GARCH on 3M Stock Log-Returns**
- Converted price series to log-returns
- ARCH effect test (Engle's LM test) to justify GARCH modeling
- Fitted **GARCH(1,1)** with constant mean; verified all parameters are significant
- Residual validation: Ljung-Box + ARCH re-test + ACF/PACF plots
- 5-step ahead **variance and volatility forecasts**

**Key Skills**: Full pipeline — data cleaning → stationarity testing → model identification → estimation → diagnostics → forecasting

---

## Tech Stack & Libraries

| Library | Purpose |
|---|---|
| `numpy`, `pandas` | Data manipulation & simulation |
| `matplotlib` | Visualization |
| `statsmodels` | ARMA/ARIMA, ACF/PACF, Ljung-Box, ADF |
| `arch` | GARCH / ARCH family models |
| `pmdarima` | `auto_arima` for automatic order selection |
| `sklearn` | Gaussian Mixture Models (GMM) |
| `ruptures` | Change-point detection |

---

## Setup

```bash
# Clone the repository
git clone https://github.com/<your-username>/25springTimeSeries.git
cd 25springTimeSeries

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook
```

---

## Key Concepts Covered

- Stationarity, unit-root tests (ADF), and differencing
- AR / MA / ARMA / ARIMA model identification, estimation, and diagnostics
- GARCH family for volatility modeling of financial returns
- Model selection: AIC, PACF cutoff, EACF
- Residual diagnostics: Ljung-Box test, ACF/PACF inspection
- Bayesian parameter estimation via MCMC
- Gaussian Mixture Models & change-point detection
- Multi-step forecasting with confidence intervals
