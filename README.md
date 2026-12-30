
# NVIDIA Volatility Forecasting & Financial Risk Modeling

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Model](https://img.shields.io/badge/Model-AR--GARCH-2E7D32)
![Distribution](https://img.shields.io/badge/Distribution-Student--t-orange)
![VaR](https://img.shields.io/badge/VaR-95%25-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Project Overview

This project explores NVIDIA (NVDA) stock return dynamics,
conditional volatility forecasting, and financial risk estimation
using econometric time series models.

The main objective is to estimate one-day-ahead Value-at-Risk
(VaR) and evaluate its statistical reliability through
out-of-sample backtesting.

## Key Results

| Metric | Result |
|---|---|
| Price observations | 650 |
| Training observations | 449 |
| Testing observations | 200 |
| Selected model | AR(2)-GARCH(1,1) |
| Innovation distribution | Student-t |
| VaR confidence level | 95% |
| Observed violation rate | 7% |
| Expected violation rate | 5% |
| Kupiec test p-value | 0.2197 |

## Dataset

- **Asset:** NVIDIA Corporation (NVDA)
- **Source:** Yahoo Finance
- **Frequency:** Daily
- **Price type:** Adjusted closing prices
- **Transformation:** Logarithmic returns

## Methodology

1. Financial data collection and preprocessing
2. Exploratory time series analysis
3. Stationarity testing using ADF and KPSS
4. Conditional mean specification using ARIMA
5. ARCH effect testing
6. GARCH model selection using AIC and BIC
7. Standardized residual diagnostics
8. Volatility and return forecasting
9. Value-at-Risk estimation
10. Expanding window backtesting and Kupiec test

## Model Specification

The selected specification combines an autoregressive
conditional mean with GARCH conditional variance and
standardized Student-t innovations.

### Conditional Mean

$$
r_t = c + \phi_1 r_{t-1} + \phi_2 r_{t-2} + \varepsilon_t
$$

### Conditional Variance

$$
\sigma_t^2 = \omega + \alpha \varepsilon_{t-1}^2
+ \beta \sigma_{t-1}^2
$$

### Value-at-Risk

$$
VaR_{t+1}^{(0.05)} =
\mu_{t+1} + \sigma_{t+1}
t_\nu^{-1}(0.05)
\sqrt{\frac{\nu-2}{\nu}}
$$

## Model Diagnostics

| Statistical test | p-value |
|---|---:|
| Ljung-Box test | 0.2812 |
| ARCH-LM test on standardized residuals | 0.9919 |
| Kupiec unconditional coverage test | 0.2197 |

## Key Findings

- Student-t innovations provide a better fit than Gaussian
  innovations according to the information criteria.
- Residual diagnostics do not reject the absence of residual
  autocorrelation or remaining ARCH effects at the 5% level.
- The observed VaR violation rate is 7%, compared with
  the theoretical rate of 5%.
- The Kupiec test does not reject the null hypothesis of
  correct unconditional coverage at the 5% significance level.

## Limitations

- The analysis focuses on a single financial asset.
- The initial ARCH-LM test does not provide statistically
  significant evidence of an ARCH effect.
- VaR evaluation is limited to unconditional coverage.
- No alternative risk forecasting benchmarks are evaluated.
- Historical performance does not guarantee future accuracy.

## Technology Stack

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Statsmodels
- ARCH
- yfinance
- Jupyter Notebook

## Reproducibility

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open and execute:

`nvidia_volatility_forecasting.ipynb`
