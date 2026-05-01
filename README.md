## 📊 Campaign IQ: Ad Campaign Performance Analyzer


An end-to-end data analysis project that applies A/B testing, hypothesis testing, regression modeling, and time-series analysis to evaluate the performance of Facebook and AdWords (now Google Ads) ad campaigns, helping marketing teams make data-driven budget decisions.

---

## 🔍 Key Questions Answered

**Exploratory**
- Which platform drives more clicks, views, and conversions on a typical day?
- How frequently do we see high-conversion days vs. low-conversion days on each platform?
- Do more clicks actually lead to more conversions — and is that relationship consistent?

**Statistical**
- Is Facebook's conversion advantage statistically significant, or could it be due to chance?
- How large is the effect, and does it hold up under non-parametric testing?
- Are the platforms' distributions normal enough to trust a t-test?

**Financial**
- Which platform is more cost-efficient on a per-conversion basis?
- What is the total annual cost difference, and what does reallocation actually save?

**Predictive**
- Given a target number of clicks, how many Facebook conversions should we expect?
- Does the model generalize — or is it overfit to 2019 data?

**Temporal**
- When during the week and year are campaigns most effective?
- Is there a stable long-run relationship between ad spend and conversions over time?

---

## 📈 Key Results

| Metric | Facebook | AdWords | Winner |
|--------|----------|---------|--------|
| Avg. Daily Conversions | **11.74** | 5.98 | ✅ Facebook |
| Avg. Click-Through Rate | **2.20%** | 1.30% | ✅ Facebook |
| Avg. Conversion Rate | **27.15%** | 10.18% | ✅ Facebook |
| Avg. Cost per Conversion | **$8.07** | $24.71 | ✅ Facebook |
| Total Annual Spend | **$32,040** | $49,266 | ✅ Facebook |
| Click-to-Conv Correlation | **0.87** | 0.45 | ✅ Facebook |
| Statistical Significance | **p < 10⁻¹³⁰** | — | ✅ Confirmed |
| Effect Size (Cohen's d) | **2.43 (Huge)** | — | ✅ Confirmed |

**Bottom line:** Switching full budget to Facebook reduces cost per conversion by ~67% and increases conversions by ~96%, representing over $17,000 in annual savings at equivalent conversion volume.

---

## 📂 Dataset

- **Source:** Annual 2019 marketing campaign data
- **Size:** 365 rows × 17 columns (one row per day)
- **Platforms:** Facebook Ads, Google AdWords
- **Features per platform:** Ad Views, Clicks, Conversions, Ad Cost, CTR, Conversion Rate, Cost per Click

---

## 🔬 Methodology

Each analytical step is documented with the rationale behind the approach — not just what was done, but why.

**1. Data Quality Assessment**
- Missing value and duplicate checks
- Type-casting of currency/percentage string columns
- Feature engineering: cost per conversion, ROI proxy, temporal features

**2. Exploratory Data Analysis**
- Distribution plots with normality visual inspection
- Violin plots, correlation heatmaps, scatter plots with regression overlays
- Conversion volume bucketing to understand performance distribution shape

**3. A/B Test Design & Normality Testing**
- Shapiro-Wilk test to validate distributional assumptions before selecting a test
- Q-Q plots for visual normality assessment
- Justified use of Welch's t-test (unequal variance) over Student's t-test

**4. Hypothesis Testing**
- Welch's two-sample t-test (primary): t = 32.88, p < 10⁻¹³⁰
- Mann-Whitney U test (non-parametric validation): p < 10⁻¹⁰⁴
- Both tests converge: it is robust to distributional assumptions

**5. Effect Size & Power Analysis**
- Cohen's d = 2.43 (Huge) - statistically AND practically significant
- Power analysis shows the effect is detectable with as few as 5 days of data
- 365-day study is highly overpowered, maximizing result reliability

**6. Cost Efficiency & ROI Analysis**
- Daily cost-per-conversion delta time series
- Annual spend vs. conversion yield comparison
- Facebook outperformed AdWords on conversions on 97%+ of all days

**7. Predictive Regression Modeling**
- Linear regression: Facebook Clicks → Conversions (R² = 76.4%)
- 5-fold cross-validation confirms generalizability (no overfitting)
- Business forecasting table: expected conversions by click target

**8. Time-Series & Seasonality Analysis**
- Monthly conversion trends and cost-per-conversion curves
- Weekday and quarterly performance segmentation
- Seasonal decomposition (trend, seasonality, residual components)
- Engle-Granger cointegration test: long-run spend–conversion equilibrium confirmed for Facebook

---

## 🛠 Tech Stack

| Category | Libraries |
|----------|-----------|
| Data Manipulation | `pandas`, `numpy` |
| Visualization | `matplotlib`, `seaborn` |
| Statistical Testing | `scipy.stats` (Shapiro-Wilk, Welch's t-test, Mann-Whitney U, Pearson/Spearman) |
| A/B Testing | Welch's t-test, Mann-Whitney U, Cohen's d, Power Analysis, Normality Testing |
| Machine Learning | `scikit-learn` (LinearRegression, cross_val_score, R², RMSE, MAE) |
| Time Series | `statsmodels` (seasonal_decompose, cointegration) |

---

## 🚀 Results Impact

- **A/B test result: Facebook is the statistically superior platform** (p < 10⁻¹³⁰, Cohen's d = 2.43)
- **+96% increase in conversions** through platform reallocation recommendation
- **~35% reduction in ad spend** at equivalent conversion volume
- **$17,000+ annual savings** identified through cost-per-conversion analysis
- Predictive model achieving **76.4% R²** for conversion forecasting from click targets
  
---

## 💡 Business Recommendations

1. **Reallocate budget to Facebook** — 96% more conversions at 35% less spend, backed by p < 10⁻¹³⁰
2. **Audit AdWords targeting** — Weak click-to-conversion correlation (r=0.45) suggests a creative or landing page issue, not a reach issue
3. **Schedule spend on Mondays & Tuesdays** — Consistently highest conversion days across the year
4. **Increase budget in May & November** — Historically lowest cost-per-conversion months
5. **Use the regression model for goal-setting** — Forecast expected conversions from any planned click target before campaign launch

---

## 🔭 Future Work

- ARIMA/Prophet forecasting for next-quarter conversion prediction
- Multi-touch attribution modeling to assess cross-platform assist conversions
- Customer LTV analysis by acquisition channel
