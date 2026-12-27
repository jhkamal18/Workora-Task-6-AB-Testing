# Workora Data Analytics – Task 6
## A/B Testing & Hypothesis Testing

**Author:** Junaid Hasan Kamal  
**Project:** Zephyrlink Fibre Checkout A/B Test  
**Tools:** Python, Pandas, NumPy, SciPy, Google Colab

---

## Project Overview

This project analyses an A/B test conducted for Zephyrlink Fibre to evaluate whether a new one-page checkout experience performs better than the existing three-step checkout.

The experiment compares two checkout variants:

- **Variant A (Control):** Existing three-step checkout.
- **Variant B (Treatment):** New one-page checkout with UPI shown first.

The primary objective is to determine whether Variant B improves the website conversion rate without reducing revenue per visitor.

> Note: Zephyrlink Fibre and the dataset are fictional practice materials provided as part of the Workora Data Analytics task.

---

## Dataset Information

- **Total Visitors:** 34,995
- **Test Period:** 6 October 2026 – 26 October 2026
- **Variant A Visitors:** 17,534
- **Variant B Visitors:** 17,461
- **Experiment Allocation:** Approximately 50:50

### Key Columns

| Column | Description |
|---|---|
| VisitorID | Unique visitor identifier |
| VisitDate | Date of website visit |
| Variant | A or B |
| Device | Mobile, Desktop or Tablet |
| TrafficSource | Visitor traffic source |
| VisitorType | New or Returning |
| Converted | Whether visitor placed an order |
| OrderValueINR | Order value in INR |

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- SciPy
- Google Colab
- Statistical Hypothesis Testing
- Data Analysis and Visualization

---

## Project Workflow

1. Dataset loading and inspection
2. Sample Ratio Mismatch (SRM) test
3. Conversion rate calculation
4. Sample size and Minimum Detectable Effect (MDE) analysis
5. Two-proportion Z-test
6. Chi-square test
7. Confidence interval calculation
8. Relative lift and Cohen's h
9. Novelty effect analysis
10. Device and visitor-type segmentation
11. Revenue per visitor guardrail analysis
12. Final business recommendation

---

## Key Results

| Metric | Variant A | Variant B |
|---|---:|---:|
| Visitors | 17,534 | 17,461 |
| Orders | 1,902 | 2,091 |
| Conversion Rate | 10.8475% | 11.9753% |
| Revenue per Visitor | ₹176.69 | ₹191.39 |
| Average Order Value | ₹1,628.86 | ₹1,598.19 |

### Statistical Findings

| Metric | Result |
|---|---:|
| Conversion Improvement | +1.1278 percentage points |
| Relative Lift | +10.3965% |
| Z-score | 3.3178 |
| P-value | 0.0009 |
| 95% Confidence Interval | +0.4616 to +1.7939 pp |
| Chi-square | 11.0079 |
| Cohen's h | 0.0355 |
| Effect Size | Small |

---

## Segment Analysis

### Device Analysis

- Mobile: Variant B showed a statistically significant improvement.
- Desktop: Variant B had a higher conversion rate, but the difference was not statistically significant.
- Tablet: No statistically significant improvement was observed.

### Visitor Type Analysis

- New Visitors: Variant B showed a statistically significant improvement.
- Returning Visitors: Variant B had a higher conversion rate, but the difference was not statistically significant.

Segment findings are exploratory and should be interpreted carefully.

---

## Revenue Guardrail

Revenue per visitor increased from ₹176.69 in Variant A to ₹191.39 in Variant B.

**Difference: +₹14.70 per visitor**

The revenue-per-visitor guardrail passed.

---

## Final Recommendation

**Launch Variant B – One-Page Checkout.**

The experiment showed a statistically significant conversion improvement of approximately 1.13 percentage points, with a relative lift of approximately 10.40%.

The p-value was below the 0.05 significance level, and the 95% confidence interval was entirely above zero. Revenue per visitor also increased.

Therefore, Variant B is the recommended option based on the experiment results.

---

## Project Files

- `4-ab-test-starter.ipynb` – Python analysis notebook
- `Workora_Task_6_AB_Testing_Decision_Memo_Junaid_Hasan_Kamal.pdf` – Final decision memo
- `README.md` – Project documentation

---

## Limitations

- The experiment ran for three weeks in October 2026.
- Orders placed after 26 October were not counted.
- Customer behaviour may differ in other seasons.
- Segment-level findings are exploratory.
- The dataset contains fictional practice data and must not be used for real business decisions.

---

## Author

**Junaid Hasan Kamal**  
BCA – Data Analytics  
Interested in Data Analytics, Business Intelligence, Python, SQL and Power BI.

**Project:** Workora Data Analytics – Task 6 of 7
