# 📊 OrderToDoor — Business Insights & Recommendations

## 1. Delivery Performance

- 54.83% of the original product-level records were marked as late deliveries.
- 23.04% recorded advance shipping.
- 17.84% were shipped on time.
- At the order level, 54.82% of orders had late-delivery risk.

## 2. Shipping Mode Analysis

| Shipping Mode  | Late Risk Rate |
| -------------- | -------------: |
| First Class    |         95.27% |
| Second Class   |         76.72% |
| Same Day       |         46.15% |
| Standard Class |         38.13% |

**Insight:** First Class recorded the highest late-delivery risk rate, while Standard Class had the lowest.

**Recommendation:** Review carrier performance, shipping commitments, and operational processes for First Class and Second Class deliveries.

## 3. Product Category Analysis

- Cleats recorded the highest number of late-risk orders: 11,228.
- Total orders containing Cleats: 20,386.
- Late-risk rate: 55.08%.

**Recommendation:** Prioritize fulfillment monitoring and inventory planning for high-volume product categories.

## 4. Geographic Analysis

- Western Europe recorded the highest number of late-risk orders: 5,585.
- Total orders: 10,010.
- Late-risk rate: 55.79%.

**Recommendation:** Review regional logistics capacity and transportation operations in high-volume regions.

## 5. Customer Segment Analysis

| Customer Segment | Late Risk Rate |
| ---------------- | -------------: |
| Consumer         |         54.73% |
| Corporate        |         54.75% |
| Home Office      |         55.23% |

- Consumer customers contributed 51.80% of all late-risk orders.
- Consumer segment recorded 18,672 late-risk orders.

**Recommendation:** Strengthen delivery monitoring across customer segments, particularly the high-volume Consumer segment.

## 6. Shipping Schedule Adherence

| Shipping Mode  | Schedule Overrun Rate |
| -------------- | --------------------: |
| First Class    |               100.00% |
| Second Class   |                79.93% |
| Same Day       |                48.36% |
| Standard Class |                39.87% |

**Insight:** First Class had the highest schedule overrun rate.

**Recommendation:** Review scheduled delivery commitments and investigate operational delays.

## 7. Statistical Analysis

Chi-Square tests and Cramér's V were used to examine associations with late-delivery risk.

| Feature       | Chi-Square | P-Value | Cramér's V |
| ------------- | ---------: | ------: | ---------: |
| Shipping Mode |  37,716.04 |  0.00\* |       0.46 |
| Market        |       8.65 |    0.07 |       0.01 |

- Shipping Mode showed a statistically significant association with late-delivery risk.
- Market showed no statistically significant association at the 0.05 significance level.

_The Shipping Mode p-value is displayed as 0.00 due to rounding; it is not exactly zero._

## 8. Key Takeaways

- Shipping Mode is an important factor associated with late-delivery risk.
- First Class and Second Class require closer operational monitoring.
- High-volume product categories and geographic regions deserve attention.
- Customer segment late-risk rates are relatively similar.
- Statistical analysis supports the association between Shipping Mode and late-delivery risk.

> These findings describe historical patterns and associations. They do not establish causal relationships.
