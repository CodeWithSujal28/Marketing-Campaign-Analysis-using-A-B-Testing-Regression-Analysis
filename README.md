# 📈 Marketing Campaign Analysis: A/B Testing & Regression | Python, SciPy, Scikit-learn

Analysis of a full year (2019) of daily **Facebook Ads vs. AdWords** campaign data to find which platform drives more conversions, using hypothesis testing, correlation, regression, trend analysis and a cointegration test.

## 🎯 Business Problem

A marketing agency runs campaigns on Facebook and AdWords and wants to know:

- Which platform generates more conversions, and is the difference statistically significant?
- How strongly do clicks relate to conversions?
- How many conversions can be expected from a given number of Facebook clicks?
- How do Facebook conversions and cost per conversion change by weekday and month?
- Is there a long-term relationship between Facebook ad cost and conversions?

## 📊 Dataset

| Item | Detail |
|---|---|
| Rows | 365 (one per day, 1 Jan – 31 Dec 2019) |
| Columns | 17 |
| Missing values | None |
| Per platform | Ad views, clicks, conversions, ad cost, click-through rate, conversion rate, cost per click |
| Data prep | Dates parsed from mixed formats; cost columns stored as text with a `$` sign were converted to numbers |

## 🛠️ Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, Statsmodels

## 🔧 Methods

1. **EDA:** distributions and boxplots of clicks and conversions for both platforms
2. **Correlation:** clicks vs. conversions for each platform
3. **A/B testing:** Welch's independent t-test (`equal_var=False`) comparing mean daily conversions, Facebook vs. AdWords, at a 5% significance level
4. **Regression:** Linear Regression predicting Facebook conversions from Facebook clicks
5. **Time analysis:** Facebook conversions by weekday and month
6. **Cost per conversion:** monthly Facebook ad cost divided by monthly conversions
7. **Cointegration:** test between Facebook ad cost and conversions

## 🔎 Results

| Analysis | Result |
|---|---|
| Average daily conversions | Facebook **11.74** vs. AdWords **5.98** |
| Welch's t-test | t = 32.88, p ≈ 9.35 × 10⁻¹³⁴ (two-sided); null hypothesis rejected, Facebook is higher |
| Clicks–conversions correlation | Facebook **0.87**, AdWords **0.45** |
| Linear Regression (Facebook) | R² = 76.35%, MSE = 2.02 |
| Example predictions | 50 clicks → about 13.0 conversions; 80 clicks → about 19.3 conversions |
| Weekday totals | Highest on Wednesday (639) and Tuesday (635); lowest on Thursday (596). Differences are small |
| Monthly conversions | Lowest in February (298), highest in December (413) |
| Cost per conversion | Lowest in November ($6.88); highest in February ($8.38) |
| Cointegration test | p ≈ 2.13 × 10⁻²⁶; evidence of a long-term relationship between cost and conversions |

**Limitations:** the regression was fitted and scored on the same data, so the R² is not an out-of-sample measure; a train/test split would be the next step. Correlation and cointegration do not prove that clicks or spend cause conversions, and results apply to this 2019 dataset only.

## 💡 Takeaways

- Facebook delivered about twice the daily conversions of AdWords, and the gap is statistically significant.
- Facebook clicks are a strong predictor of conversions, while AdWords clicks are a weaker one.
- Cost per conversion varies by month, so budget timing could improve efficiency.

## 📂 Repository Contents

- `marketing_campaign.csv` — dataset
- `AB_Testing_Marketing_Campaigns.ipynb` — full analysis
- `Marketing_Campaign_Analysis_Project_Report.pdf` — project report

## 👤 Author

**Sujal Mondal** — Aspiring Data Analyst
GitHub: [CodeWithSujal28](https://github.com/CodeWithSujal28) · LinkedIn: [Sujal Mondal](https://www.linkedin.com/in/sujal-mondal/)
