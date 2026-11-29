# Marketplace Product Analytics, Unit Economics & A/B Testing

## Project Overview

In this project, I conducted a comprehensive product analysis of an e-commerce marketplace using historical data for 2024.

My main objectives were to evaluate product performance, identify the potential drivers of declining revenue, assess monetization and marketing efficiency, identify growth opportunities, and evaluate the results of an A/B experiment.

The marketplace operates on a commission-based business model, generating 5% of each transaction's total value.

## Dataset

The analysis is based on several datasets:

- **Users** — registration dates, demographic characteristics, regions, acquisition channels, and customer segments.
- **Events** — user activity, product views, clicks, shopping cart interactions, checkout events, device types, and operating systems.
- **Orders** — transaction history, product categories, quantities, prices, and order values.
- **Campaign Costs** — monthly marketing expenditure by acquisition channel.
- **A/B Testing Data** — user activity, sessions, transactions, and experimental group assignments.

## Project Objectives

- Evaluate overall product health and key performance indicators.
- Analyze revenue dynamics, monetization, and unit economics.
- Assess customer acquisition efficiency and cohort performance.
- Identify conversion funnel bottlenecks.
- Discover growth opportunities through user segmentation.
- Formulate data-driven product hypotheses.
- Evaluate the effectiveness of a promotional incentive through A/B testing.

## Project Workflow

### 1. Exploratory Data Analysis

I performed data preprocessing, examined dataset structures, checked data quality, and explored user behavior and transaction patterns.

### 2. Product Performance Analysis

I analyzed the dynamics of key product metrics:

- Revenue;
- Number of orders;
- Monthly Active Users (MAU);
- New users;
- Average Revenue per User (ARPU);
- Average Revenue per Paying User (ARPPU);
- Average Order Value (AOV);
- Conversion Rate (CR).

The analysis provided an overview of product performance and helped identify negative trends requiring further investigation.

### 3. Monetization and Unit Economics

I evaluated customer acquisition costs, revenue generation, and marketing efficiency using:

- Customer Acquisition Cost (CAC);
- Lifetime Value (LTV);
- Return on Investment (ROI);
- Payback Period;
- Cohort analysis.

I compared customer cohorts to identify changes in acquisition quality and marketing efficiency over time.

### 4. Customer Segmentation and Funnel Analysis

I conducted a detailed analysis across multiple dimensions:

- Customer segments;
- Acquisition channels;
- Geographic regions;
- Product categories;
- Device types;
- Operating systems.

I analyzed conversion funnels, identified underperforming segments, and formulated product hypotheses based on the observed patterns.

### 5. A/B Testing

I evaluated an experiment designed to increase first-purchase conversion among users acquired through TikTok by offering a first-purchase bonus.

The analysis included:

- Statistical hypothesis formulation;
- Experimental group validation;
- Primary, secondary, and guardrail metric evaluation;
- Two-proportion Z-tests;
- Student's t-tests;
- Ratio metric linearization;
- Statistical significance assessment.

## Key Findings

- Marketplace revenue declined significantly in the second half of 2024 despite an increase in new users.
- The revenue decline was associated with fewer orders and lower purchase conversion rates.
- More recent customer cohorts demonstrated weaker monetization and longer payback periods.
- TikTok generated substantial user acquisition growth but demonstrated relatively low conversion rates.
- Desktop, Android, and Windows users experienced a more pronounced decline in purchase conversion.
- Regular and medium-frequency buyers represented important opportunities for improving monetization.
- The A/B test showed statistically significant improvements in first-purchase conversion, ARPU, and ARPPU, while AOV did not change significantly.

## Business Recommendations

Based on my findings, I proposed the following recommendations:

- Investigate potential technical issues in the checkout process.
- Reassess marketing budget allocation across acquisition channels.
- Introduce personalized offers for high-value customer segments.
- Implement the first-purchase bonus for TikTok users, with continued monitoring of its financial impact.
- Develop additional promotional strategies aimed at increasing average order value.

## Technologies and Libraries

- **Python** — data analysis and statistical testing;
- **Pandas** — data preprocessing, transformation, and aggregation;
- **NumPy** — numerical computations;
- **Matplotlib** — data visualization;
- **Seaborn** — statistical visualization;
- **SciPy** — statistical hypothesis testing;
- **Statsmodels** — proportion testing;
- **Jupyter Notebook** — analytical development and documentation.

## Skills Demonstrated

Product Analytics · Exploratory Data Analysis · Unit Economics · Cohort Analysis · Customer Segmentation · Funnel Analysis · Marketing Analytics · A/B Testing · Statistical Hypothesis Testing · Data Visualization · Business Recommendations
