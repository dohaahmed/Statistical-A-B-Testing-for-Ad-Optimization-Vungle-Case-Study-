# 📊 Vungle A/B Testing Analysis – eRPM Performance Evaluation

## 📌 Project Overview
Vungle, a mobile ad-serving company, conducted an A/B test to compare the performance of its existing algorithm (Algorithm A) against a newly developed data science algorithm (Algorithm B). The purpose of this project is to evaluate whether Algorithm B delivers a statistically significant improvement in revenue efficiency and to provide a recommendation to the CEO on whether to adopt the new algorithm.
The main performance metric analyzed is eRPM (effective revenue per 1,000 impressions), which measures revenue efficiency across mobile ad traffic.

## 🎯 Objective
Compare Algorithm A vs Algorithm B using 30 days of A/B testing data
Measure differences in mean eRPM
Apply statistical inference using:
Sampling concepts
Central Limit Theorem (CLT)
Confidence intervals
Hypothesis testing (two-sample t-test)
Provide a final business recommendation based on statistical evidence
## 🗂 Dataset
File: UV6968-XLS-ENG.xlsx
Observation period: 30 days
Key variables include:
Impressions
Completes
Clicks
Installs
eRPM

## 🔍 Methods Used
1) Exploratory Data Analysis (EDA)
Summary statistics (mean, standard deviation)
Visualization of eRPM across time
Distribution plots (histograms)
2) Statistical Testing
A two-sample t-test was performed to compare mean eRPM values between Algorithm A and B.
Hypotheses
H0: μA = μB (no difference between algorithms)
H1: μB > μA (Algorithm B is better)

## 📈 Results Summary
Metric	Algorithm A	Algorithm B
Mean eRPM	3.34	3.46
Standard Deviation	0.26	0.40
Sample Size	30	30
t-test Result
t-statistic = 1.33
critical value ≈ 1.70 (α = 0.05, one-tailed)
✅ Since 1.33 < 1.70, we fail to reject the null hypothesis.
➡️ The difference between algorithms is not statistically significant.
✅ Business Recommendation
Although Algorithm B shows a slightly higher average eRPM (+0.12), the improvement is not statistically significant, and Algorithm B exhibits higher variability.
Recommendation:
✅ Continue using Algorithm A as the primary system
🔁 Continue testing Algorithm B with:
Larger sample sizes
More controlled segments
Longer experiment duration

## 📊 Visualizations Included
eRPM trends across time (A vs B)
Average eRPM with confidence intervals
Histogram of eRPM distribution (A vs B)

## 🧠 Key Insights
Algorithm B has higher average eRPM but also higher volatility.
The observed improvement may be due to random daily fluctuations.
Algorithm A is more consistent and stable across time.
## 🛠 Tools & Technologies
Python (Pandas, Matplotlib)
Excel dataset input
Statistical testing methods (t-test, confidence intervals)
