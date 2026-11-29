# FinTech Product Analytics & Onboarding A/B Testing

## Project Overview

In this project, I conducted a comprehensive product analysis and evaluated an A/B experiment for SollmaFin, an international investment platform designed for beginner investors.

The platform enables users to invest in stocks, currencies, cryptocurrencies, exchange-traded funds (ETFs), and other financial assets through mobile and web applications. Its primary markets are Brazil, Mexico, Colombia, and Argentina.

Despite stable user acquisition of approximately 700 installations per day, the platform faced challenges related to user engagement, repeat deposits, and investment activity.

The product team hypothesized that insufficient financial literacy prevented users from making informed investment decisions. To address this issue, an educational onboarding experience was introduced to provide detailed information about financial assets and their associated risks.

My objective was to evaluate the effectiveness of this product feature, identify growth opportunities, and formulate data-driven business recommendations.

## Dataset

The analysis is based on two datasets:

- `pa_sollmafin_hist.csv` — historical user activity from April 1 to June 1, 2025.
- `pa_sollmafin_abt.csv` — experimental data for new users registered between June 2 and June 15, 2025.

Both datasets contain the following variables:

| Variable | Description |
|---|---|
| `user_id` | Unique user identifier |
| `country_code` | Country code |
| `platform` | Mobile or web platform |
| `first_ts` | First user activity timestamp |
| `first_dt` | First user activity date |
| `event_ts` | Event timestamp |
| `event_name` | Type of user interaction |
| `amount` | Brokerage account deposit amount |
| `asset` | Type of financial asset |
| `risk_level` | Investment risk level |

The experimental dataset also contains two additional variables:

- `ab_test` — experiment identifier;
- `group` — experimental group assignment.

## Project Objectives

- Analyze historical user behavior and acquisition dynamics.
- Evaluate user conversion funnels and identify potential bottlenecks.
- Investigate the relationship between investment risk and repeat deposits.
- Analyze deposit amounts and user engagement.
- Evaluate the impact of educational onboarding through A/B testing.
- Apply statistical hypothesis testing and bootstrap techniques.
- Formulate recommendations for improving product performance and monetization.

## Experimental Design

New users were randomly assigned to two experimental groups:

- **Control Group (A):** Standard onboarding without mandatory financial education.
- **Test Group (B):** Updated educational onboarding with detailed explanations of financial assets and investment risks.

User activity was monitored for one week following group assignment.

### Product Hypotheses

- **Growth hypothesis:** Educational onboarding improves users' understanding of financial markets and increases conversion to the second deposit.
- **Risk hypothesis:** Detailed information about investment risks may discourage beginner investors and reduce first-deposit conversion.
- **Additional hypothesis:** Users investing in high-risk assets become more likely to make repeat deposits after completing educational onboarding.

### Experiment Metrics

| Metric Type | Metric |
|---|---|
| Primary | Average total deposit amount per user |
| Guardrail | Registration-to-first-deposit conversion |
| Secondary | First-to-second-deposit conversion |
| Secondary | Average total deposit amount per depositing user |

## Project Workflow

### 1. Data Preprocessing and Exploratory Data Analysis

I performed:

- Data quality assessment;
- Duplicate and missing value analysis;
- Data preprocessing and transformation;
- Deposit distribution analysis;
- Outlier identification;
- User acquisition dynamics analysis.

### 2. Historical Product Analysis

I analyzed historical user behavior to understand existing product challenges before evaluating the new onboarding experience.

The analysis included:

- User acquisition trends;
- Conversion funnel construction;
- Mobile and web platform comparison;
- User segmentation by investment risk level;
- First and repeat deposit analysis;
- Identification of conversion bottlenecks.

### 3. A/B Testing and Statistical Analysis

I evaluated the impact of the updated onboarding on key product metrics by comparing the control and test groups.

The statistical methodology included:

- Statistical hypothesis formulation;
- Experimental group validation;
- Two-proportion Z-tests;
- Welch's t-tests;
- Statistical significance assessment;
- Relative metric changes;
- Cumulative p-value monitoring.

### 4. Bootstrap Analysis

I applied bootstrap resampling to investigate how educational onboarding affected different segments of depositing users.

Using 1,000 bootstrap iterations and 95% confidence intervals, I compared the 25th, 50th, and 75th percentiles of total deposit amounts between the experimental groups.

This approach allowed me to investigate changes in deposit distributions beyond average values and identify potential risks hidden within aggregated metrics.

### 5. Business Recommendations

Based on the historical analysis and experimental results, I formulated recommendations regarding:

- Potential implementation of educational onboarding;
- Improvement of repeat deposit conversion;
- User engagement and investment activity;
- Monitoring of primary and guardrail metrics;
- Further product experimentation.

## Technologies and Libraries

- **Python** — data analysis and statistical calculations;
- **Pandas** — data preprocessing, transformation, and aggregation;
- **NumPy** — numerical computations and bootstrap resampling;
- **Matplotlib** — data visualization;
- **Seaborn** — statistical visualization;
- **SciPy** — statistical hypothesis testing;
- **Statsmodels** — two-proportion Z-tests;
- **Jupyter Notebook** — analytical development and documentation.

## Skills Demonstrated

- Product Analytics
- Exploratory Data Analysis
- A/B Testing
- Experiment Evaluation
- Statistical Hypothesis Testing
- Bootstrap Resampling
- Conversion Funnel Analysis
- Customer Segmentation
- User Behavior Analysis
- Data Visualization
- FinTech Analytics
- Business Recommendations
