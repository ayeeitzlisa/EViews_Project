# 📈 House Price Index Time Series Analysis & Forecasting

## Description
This project analyzes the historical dynamics, structural components, and short-term trajectory of Romania's Housing Price Index. Using official quarterly unadjusted data from Eurostat covering 2009 Q1 – 2025 Q2 (66 observations), the study applies classical time series decomposition, Hodrick-Prescott filtering, and exponential smoothing models in EViews and Microsoft Excel.

## Methodology & Key Findings
- Trend & Structural Phases: Visual inspection of the chronogram highlights a sharp post-2009 financial crisis contraction (`2009–2012`), a period of market equilibrium (`2012–2016`), and a sustained upward expansion from `2016` through `2025`.
- Seasonality Analysis (Ratio-to-Moving-Average): Multiplicative seasonal scaling factors (`Q1: 1.004`, `Q2: 1.008`, `Q3: 0.991`, `Q4: 0.997`) remain tightly centered around `1.00`, confirming that quarterly housing prices exhibit no significant seasonal pattern.
- Business Cycle Extraction (Hodrick-Prescott Filter, $\lambda = 1600$): Separating the smooth long-term trend from the cyclical component reveals clear macroeconomic swings—most notably the `2009–2012` recession, a `2016–2018` expansion, a `2021` dip linked to the COVID-19 pandemic, and a subsequent post-pandemic recovery.
- Model Validation & Forecasting (Holt-Winters): Using an 80/20 train-test split (`53` training observations from `2009 Q1 – 2022 Q1`; `13` test observations from `2022 Q2 – 2025 Q2`), Holt-Winters No Seasonal ($\text{RMSE} = 1.69$, $\text{MAPE} = 0.81\%$) outperformed Holt-Winters Multiplicative ($\text{RMSE} = 1.93$, $\text{MAPE} = 1.04\%$). Applying the optimal model ($\alpha = 0.78, \beta = 0.20$) to the full sample forecasts steady upward momentum from `164.39` (`2025 Q3`) to `169.83` (`2026 Q2`).
