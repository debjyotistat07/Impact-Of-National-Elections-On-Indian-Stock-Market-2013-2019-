📊 Impact of National Elections on the Indian Stock Market (2013–2019)

🔎 Overview

This project investigates how the 2014 and 2019 Indian general elections affected the Nifty 50 index.
The analysis covers daily stock market data (Jan 2013 – Dec 2019) with columns:
date, open, high, low, close, shares_traded, turnover.

📂 Methodology

Computed daily returns and log returns.

Constructed rolling volatility (30-day) and turnover ratios.

Applied event study framework around election result days:

2014: May 16

2019: May 23

Conducted:

t-tests on abnormal returns (AR)

Welch’s test for turnover ratio pre vs. post

Multiple Linear Regression (to control for other factors)

Linear Hypothesis Test (comparing election years)

📈 Results
1. Distribution of Returns

(Boxplot of daily returns during election vs. non-election periods)
➡️ No significant difference in mean returns, though volatility increases slightly.

2. Cumulative Abnormal Returns (CAR)

2014: Strong positive CAR → markets reacted with optimism.

2019: Flat CAR → muted reaction.

3. Turnover Ratios

2014: Turnover ratio significantly ↑ post-election (p = 0.011).

2019: No significant change (p = 0.57).

4. Multiple Linear Regression

Model:

ret ~ election2014 + election2019 + lag(ret,1) + vol_30 + turnover_ratio

| Variable         | Coefficient | Significance      |
| ---------------- | ----------- | ----------------- |
| Election 2014    | +0.0021     | Not sig.          |
| Election 2019    | -0.0006     | Not sig.          |
| Lag(Return)      | +0.0838     | **Sig. (p<0.01)** |
| Volatility (30d) | +0.1432     | Not sig.          |
| Turnover Ratio   | +0.0005     | Not sig.          |


➡️ Neither 2014 nor 2019 elections had a statistically significant effect on daily returns after controlling for volatility and turnover.
➡️ Lagged returns were significant → markets show short-term autocorrelation.

5. Linear Hypothesis Test

Tested whether the effect of 2014 vs 2019 elections was statistically different:

H0: election2014 = election2019
F(1,1690) = 1.03, p = 0.3097


➡️ Result: No significant difference in stock market return response between the two elections.

📝 Conclusion

2014 election: noticeable short-term optimism and higher turnover.

2019 election: muted response, markets already priced in expectations.

Regression & hypothesis testing: Elections do not significantly alter daily returns, and 2014’s effect was not statistically different from 2019’s.

Suggests that the Indian stock market has become more efficient and resilient to election outcomes.


