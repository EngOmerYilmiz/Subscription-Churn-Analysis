# Subscription-Churn-Analysis
The aim of the analysis is to compare canceled and retained subscribers, identify the three strongest adjusted associations with cancellation, and estimate their magnitude. The notebook retains the original analysis code and saved outputs. The explanations describe each step; they do not constitute a fresh execution or validation of the analysis.
# Subscription Churn Analysis | Python & Statistical Modeling

## Project Overview

This project investigates customer subscription cancellation using Python, statistical hypothesis testing, and logistic regression. The objective is to identify the strongest factors associated with customer churn, quantify their impact, and provide actionable business recommendations.

The dataset is highly imbalanced, with fewer than 10% of subscribers canceling their subscriptions.

## Project Objectives

- Explore and assess data quality.
- Analyze differences between canceled and retained subscribers.
- Identify statistically significant factors associated with cancellation.
- Determine the three strongest factors using likelihood-ratio testing.
- Estimate their impact on cancellation odds and probability.
- Provide evidence-based customer retention recommendations.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

## Dataset Features

| Feature | Description |
|---|---|
| Subscriber ID | Unique subscriber identifier |
| Subscription Date | Subscription start date |
| Subscription Plan | Customer subscription category |
| Monthly Price | Monthly subscription cost |
| Billing Cycle | Subscription payment frequency |
| Tenure Months | Subscription duration |
| Payment Method | Customer payment method |
| Support Tickets | Number of customer support tickets |
| Average Monthly Sessions | Customer engagement frequency |
| Discount Percentage | Applied subscription discount |
| Attended Onboarding | Onboarding participation |
| Cancel Subscription | Binary target variable |

## Analytical Methodology

### 1. Data Cleaning and Exploration

- Data structure and quality assessment.
- Missing values and duplicate detection.
- Variable classification and target distribution analysis.
- Class imbalance assessment.

### 2. Exploratory Data Analysis

- Descriptive statistics.
- Numerical and categorical comparisons.
- Cancellation rate analysis.
- Data visualization.

### 3. Statistical Hypothesis Testing

- Welch's independent samples t-test.
- Chi-square test of independence.
- 95% confidence intervals.
- Benjamini–Hochberg multiple testing correction.

### 4. Logistic Regression

- Categorical variable encoding.
- Multivariable logistic regression.
- Variance Inflation Factor (VIF) analysis.
- Multicollinearity correction.
- Adjusted odds ratios and average marginal effects.

Monthly Price was excluded from the refined model because it was completely determined by Subscription Plan.

### 5. Factor Importance

Likelihood-ratio tests were used to evaluate the contribution of each factor by comparing the full logistic regression model with reduced models.

## Key Findings

### Top Three Factors Associated with Cancellation

| Rank | Factor | LR Statistic | Adjusted P-value |
|---|---|---:|---:|
| 1 | Support Tickets | 36.98 | < 0.000001 |
| 2 | Attended Onboarding | 12.14 | 0.001972 |
| 3 | Average Monthly Sessions | 11.22 | 0.002163 |

All three factors remained statistically significant after multiple testing correction.

### Estimated Impact

| Factor | Odds Ratio | Change in Odds | Probability Change |
|---|---:|---:|---:|
| Support Tickets | 1.1320 | +13.20% | +1.01 pp |
| Attended Onboarding | 0.6068 | −39.32% | −4.11 pp |
| Average Monthly Sessions | 0.9855 | −1.45% | −0.12 pp |

*pp = percentage points.*

- Each additional support ticket is associated with a 13.20% increase in cancellation odds.
- Onboarding participation is associated with a 39.32% reduction in cancellation odds.
- Each additional monthly session is associated with a 1.45% reduction in cancellation odds.

### Statistical Confidence

| Factor | Odds Ratio 95% CI | Probability Change 95% CI |
|---|---|---|
| Support Tickets | 1.0891–1.1765 | +0.69 to +1.33 pp |
| Attended Onboarding | 0.4575–0.8047 | −6.45 to −1.77 pp |
| Average Monthly Sessions | 0.9771–0.9940 | −0.19 to −0.05 pp |

## Metric Selection

Odds ratios, marginal effects, likelihood-ratio statistics, adjusted p-values, and confidence intervals were selected to evaluate the strength, direction, magnitude, and statistical uncertainty of the identified associations.

Because the dataset is imbalanced, accuracy and precision alone would be insufficient for evaluating predictive performance. Recall, F1-score, PR-AUC, and probability calibration are recommended for future predictive model validation.

## Actionable Business Recommendation

Implement a proactive customer retention program that identifies subscribers with repeated support tickets, low engagement, and incomplete onboarding.

Prioritize timely complaint resolution and personalized customer outreach. Evaluate the program through a controlled pilot and monitor cancellation rates against a comparison group.

## Repository Contents

| File | Description |
|---|---|
| Subscription_Churn_Annotated.ipynb | Complete Python analysis with step-by-step explanations |
| Subscription_Churn_Report.pdf | Statistical analysis report |
| subscriptions-churn.csv | Original dataset, if permitted for publication |
| README.md | Project documentation |

## Project Files

- [Jupyter Notebook](Subscription_Churn_Annotated.ipynb)
- [Statistical Analysis Report](Subscription_Churn_Report.pdf)

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Update the dataset file path.
5. Run the notebook cells sequentially.

## Limitations

- Highly imbalanced target distribution.
- Multicollinearity between Subscription Plan and Monthly Price.
- Statistical associations do not establish causation.
- Predictive performance and calibration require further validation.
- Observation independence and predictor timing require verification.

## Conclusion

Customer support interactions, onboarding participation, and customer engagement emerged as the strongest factors associated with subscription cancellation. These findings provide a statistical foundation for developing targeted customer retention strategies and improving the overall subscriber experience.

## Author

**Omer Ibrahim**

Chemical Engineer | Data Analyst | Google Certified Data Analytics Professional

Skills: Python, SQL, Excel, Power BI, Tableau, Statistical Analysis and Business Intelligence.
