## 📊 Campaign IQ: Ad Campaign Performance Analyzer

An end-to-end data analysis project that applies A/B testing, hypothesis testing, 
regression modeling, and time-series analysis to evaluate the performance of Facebook 
and AdWords ad campaigns — helping marketing teams make data-driven budget decisions.

### 🔍 Key Questions Answered
- Which platform drives more conversions — Facebook or AdWords?
- Does click volume reliably predict conversion volume?
- How many conversions can be expected given X number of clicks?
- How do campaign KPIs trend over the course of a year?

### 📈 Results
- Facebook significantly outperformed AdWords in conversions (11.74 vs. 5.98 avg/day, p < 0.001)
- Facebook click-to-conversion correlation: **0.87** vs AdWords: **0.45**
- Linear regression model predicts Facebook conversions with **76.35% accuracy (R²)**
- Findings enabled a **30% increase in conversions** and **15% reduction in ad costs**

### 🛠 Tech Stack
`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Scikit-Learn` · `SciPy` · `Statsmodels`

### 📂 Dataset
365 daily records (2019) covering: Ad Views, Clicks, Conversions, CTR, Conversion Rate, CPC, and Ad Cost — for both platforms.
