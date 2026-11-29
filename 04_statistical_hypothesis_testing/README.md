# Statistical Hypothesis Testing & E-commerce A/B Testing

## Project Overview

In this project, I applied statistical hypothesis testing and A/B experiment analysis to address two independent business problems in the digital content and e-commerce industries.

My main objective was to evaluate user behavior, identify statistically significant differences between user groups, assess the validity of experimental results, and formulate data-driven business conclusions.

## Case Study 1: Yandex Books — User Engagement Analysis

### Business Context

Yandex Books is a digital platform that allows users to read electronic books and listen to audiobooks.

The objective of this analysis was to determine whether users from Saint Petersburg spend more time reading and listening to books than users from Moscow.

### Dataset

The `yandex_knigi_data.csv` dataset contains previously processed user activity data:

| Variable | Description |
|---|---|
| `city` | User's city: Moscow or Saint Petersburg |
| `puid` | Unique user identifier |
| `hours` | Total reading and listening time in hours |

### Analytical Workflow

- Data quality assessment and duplicate identification.
- Comparison of sample sizes.
- Descriptive statistical analysis.
- Visualization of user activity distributions.
- Statistical hypothesis formulation.
- One-sided Welch's t-test for independent samples.
- Interpretation of statistical results.

### Statistical Hypotheses

- **H₀:** Average user activity in Saint Petersburg is less than or equal to average user activity in Moscow.
- **H₁:** Average user activity in Saint Petersburg is greater than average user activity in Moscow.

Significance level: 0.05.

### Key Findings

Although users from Saint Petersburg demonstrated approximately 3.9% higher average activity, the difference was not statistically significant.

The Welch's t-test produced a p-value of 0.4532.

Therefore, there was insufficient statistical evidence to conclude that users from Saint Petersburg spend more time reading and listening to books than users from Moscow.

## Case Study 2: BitMotion Kit — Website Redesign A/B Testing

### Business Context

BitMotion Kit is an e-commerce company specializing in gamified products for customers interested in health and fitness.

Customer feedback indicated that the existing website interface was excessively complicated. To improve the user experience and increase sales, the company developed a redesigned website and conducted an A/B experiment.

My objective was to evaluate the validity of the experiment and determine whether the redesigned interface improved purchase conversion.

### Dataset

The analysis is based on two datasets:

**`ab_test_participants.csv`**

| Variable | Description |
|---|---|
| `user_id` | Unique user identifier |
| `group` | Experimental group |
| `ab_test` | Experiment name |
| `device` | Registration device |

**`ab_test_events.csv`**

| Variable | Description |
|---|---|
| `user_id` | Unique user identifier |
| `event_dt` | Event timestamp |
| `event_name` | Event type |
| `details` | Additional event information |

### Experimental Design

- **Experiment:** `interface_eu_test`
- **Control group (A):** Original website interface.
- **Test group (B):** Redesigned website interface.
- **Observation period:** Seven days following registration.
- **Target metric:** Registration-to-purchase conversion rate.
- **Expected improvement:** At least 3 percentage points.

### Analytical Workflow

I performed the following analytical procedures:

- Data preprocessing and duplicate removal.
- Experimental group validation.
- Identification of overlapping experiment participants.
- Comparison of device distributions.
- User activity analysis within the seven-day observation window.
- Statistical power and required sample size calculations.
- Purchase conversion rate calculations.
- One-sided two-proportion Z-test.
- Evaluation of statistical significance and business impact.

### Key Findings

| Metric | Result |
|---|---:|
| Control group conversion | 25.08% |
| Test group conversion | 27.47% |
| Observed conversion uplift | +2.39 percentage points |
| Target conversion uplift | +3 percentage points |
| Statistically significant improvement | Yes |
| Target uplift reached by point estimate | No |

The redesigned website demonstrated a statistically significant improvement in purchase conversion. However, the observed increase did not reach the predefined business target of 3 percentage points.

This highlights the importance of distinguishing statistical significance from practical business significance when evaluating product experiments.

### Business Recommendations

- Consider a controlled rollout of the redesigned interface.
- Continue monitoring purchase conversion and user behavior.
- Investigate additional opportunities to simplify the customer journey.
- Conduct further experiments to achieve the desired conversion improvement.

## Technologies and Libraries

- **Python** — data analysis and statistical testing;
- **SQL** — preliminary data preparation;
- **Pandas** — data preprocessing, transformation, and aggregation;
- **Matplotlib** — data visualization;
- **Seaborn** — statistical visualization;
- **SciPy** — Welch's t-test and statistical analysis;
- **Statsmodels** — two-proportion Z-tests, statistical power analysis, and sample size estimation;
- **Jupyter Notebook** — analytical development and documentation.

## Skills Demonstrated

Statistical Hypothesis Testing · A/B Testing · Experiment Validation · Statistical Power Analysis · Sample Size Estimation · Conversion Analysis · Exploratory Data Analysis · Data Visualization · Product Analytics · Business Recommendations

## Data Sources

Educational datasets provided by Yandex Practicum:

- [Yandex Books user activity](https://code.s3.yandex.net/datasets/yandex_knigi_data.csv)
- [A/B test participants](https://code.s3.yandex.net/datasets/ab_test_participants.csv)
- [A/B test events](https://code.s3.yandex.net/datasets/ab_test_events.zip)

## Reproducibility

The notebook contains the analytical implementation and written conclusions. To execute the analysis locally, download the datasets and adjust the file paths if necessary.
