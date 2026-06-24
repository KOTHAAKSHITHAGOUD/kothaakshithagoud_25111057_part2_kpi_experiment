# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context

The company is a subscription-based digital product business that launched a new onboarding and activation campaign.

The purpose of this experiment was to understand whether the new onboarding experience improves user conversion and early engagement compared to the existing onboarding flow.

Users were divided into two groups:

- Control Group: Existing onboarding experience
- Treatment Group: New onboarding campaign experience

The main business decision is whether the new campaign should be launched for all users.

The decision impacts:
- User growth
- Conversion performance
- Revenue generation
- Customer experience

Evidence required before making the decision:
- Improvement in conversion metrics
- Statistical significance of experiment results
- Evaluation of business risks through guardrail metrics

---

# Dataset Description

The experiment dataset contains user-level information including:

- User ID
- Signup date
- Experiment group
- Region
- Device type
- Traffic source
- Plan type
- Landing page activity
- Trial activity
- Onboarding completion
- Paid conversion
- Revenue
- Support tickets
- Refund requests
- Days to convert
- Engagement score

The dataset was cleaned and analyzed before performing the experiment evaluation.

---

# Data Preparation and Quality Checks

The following data quality checks were performed:

## Missing Value Check

Checked all columns for missing values.

Result:

No significant missing values were identified.

---

## Duplicate User ID Check

Checked user IDs for duplicate records.

Result:

Duplicate IDs were reviewed and handled to maintain user-level analysis accuracy.

---

## Invalid Binary Value Check

Validated binary fields:

- Visited landing page
- Started trial
- Completed onboarding
- Converted to paid
- Refund requested

Result:

Binary values were checked for consistency.

---

## Revenue Outlier Check

Revenue values were reviewed for unusual values.

Result:

Revenue data was checked before calculating revenue-related metrics.

---

## Segment Distribution Check

Experiment groups were compared across:

- Region
- Device type
- Traffic source
- Plan type

to ensure balanced user distribution.

---

# North Star Metric

## Paid Conversion Rate

The selected North Star Metric is:

**Paid Conversion Rate**

Paid Conversion Rate measures the percentage of users who successfully become paying customers.

This metric was selected because the main objective of the onboarding campaign is to increase user activation and generate business growth.

Supporting metrics include:

- Landing page visit rate
- Trial start rate
- Onboarding completion rate
- Engagement score
- Revenue metrics

These metrics provide additional context but do not directly represent successful monetization.

---

# KPI Tree Summary

The KPI tree explains how the North Star Metric is influenced by different business drivers.

## North Star Metric

Paid Conversion Rate

## Primary KPI Drivers

### 1. User Acquisition

Sub-drivers:
- Landing page visits
- Traffic source performance

### 2. User Activation

Sub-drivers:
- Trial starts
- Onboarding completion

### 3. Monetization

Sub-drivers:
- Paid conversions
- Revenue generation

## Guardrail Metrics

The following metrics were monitored to avoid optimizing conversion at the cost of business health:

- Refund rate
- Support ticket rate
- Revenue quality

KPI tree image:
in kpi_tree_preview




---

# Experiment Analysis Approach

The experiment compared Control and Treatment groups using:

## Conversion Metrics

- Landing page visit rate
- Trial start rate
- Onboarding completion rate
- Paid conversion rate

## Revenue Metrics

- Average revenue per user
- Average revenue per converted user

## Experience Metrics

- Engagement score
- Support ticket rate
- Refund rate
- Days to convert

Segment-level analysis was performed using:

- Region
- Device type
- Traffic source

---

# Experiment Results Summary

The Treatment group showed improvement in the main success metric.

## Paid Conversion Rate

Control:

3.19%

Treatment:

7.04%

Improvement:

+3.85 percentage points

Other improvements:

- Higher onboarding completion
- Higher engagement score
- Faster conversion time
- Slight increase in revenue per user

However, some risks were identified:

- Increased support tickets
- Lower revenue per converted user

---

# Hypothesis Test Summary

The hypothesis test evaluated whether the Treatment group's improvement in Paid Conversion Rate was statistically significant.

## Hypothesis

Null Hypothesis:

There is no difference in Paid Conversion Rate between Control and Treatment.

Alternative Hypothesis:

Treatment has a higher Paid Conversion Rate than Control.

## Test Details

- Test type: One-tailed two proportion test
- Significance level: 5%
- Metric tested: Paid Conversion Rate

## Result

P-value:

0.000549

Decision:

Reject Null Hypothesis

The result provides statistical evidence that the Treatment experience improves paid conversion.

---

# Guardrail Metrics Considered

The following guardrails were evaluated:

## Refund Rate

Treatment showed a slight increase in refund requests.

Risk:

Low, but requires monitoring.

---

## Support Ticket Rate

Support tickets increased:

Control:
14.78%

Treatment:
24.79%

Risk:

The new experience may create additional user confusion.

---

## Revenue Quality

Average revenue per converted user decreased:

Control:
1630.10

Treatment:
770.41

Risk:

More conversions may not translate into higher-value customers.

---

# Final Recommendation

## Launch Only With Monitoring

The Treatment experience should be launched gradually.

Reason:

Positive impact:

- Significant improvement in Paid Conversion Rate
- Better engagement
- Faster conversion

Risks:

- Increased support demand
- Reduced revenue per converted user

Recommended actions:

- Perform phased rollout
- Monitor guardrail metrics
- Investigate support issues
- Analyze revenue quality
- Continue segment monitoring

---

# Assumptions and Limitations

Assumptions:

- Experiment groups are representative of users.
- Conversion tracking is accurate.
- User-level data is reliable.

Limitations:

- Long-term retention was not evaluated.
- Revenue quality requires additional analysis.
- Some segments may behave differently after rollout.

---

# Repository Structure
part2_kpi_experiment/

├── data/
│ └── campaign_experiment_data.xlsx

├── analysis/
│ ├── experiment_analysis.xlsx
│ └── hypothesis_test_notes.md

├── outputs/
│ ├── kpi_tree.png
│ ├── experiment_summary.xlsx
│ └── recommendation_memo.md

├── screenshots/
│ ├── summary_metrics.png
│ ├── hypothesis_test_output.png
│ └── kpi_tree_preview.png

└── README.md

