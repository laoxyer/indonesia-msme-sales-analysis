# Indonesia MSME Sales Analysis - Final Report

## Executive Summary

1. **The business generated IDR 605.3 million from 1,500 orders.** The average order value was IDR 403.5 thousand. Implication: revenue concentration and basket value deserve more attention than order count alone.

2. **Home & Living contributed 35.7% of revenue.** Its IDR 215.9 million of revenue came from 290 orders, 537 units, and an average order value of IDR 744.5 thousand. Implication: protect category availability and prioritize higher-value merchandising.

3. **The top 20% of orders generated 50.5% of revenue.** These 300 orders had an average value of IDR 1.019 million. Implication: preserve service quality and basket-building for high-value orders.

4. **DKI Jakarta and Jawa Barat generated 53.9% of revenue.** DKI Jakarta led at IDR 176.2 million, followed by Jawa Barat at IDR 149.9 million. Implication: maintain investment in the core two provinces and test controlled growth in high-AOV regions.

5. **COD represented 26.8% of revenue.** COD generated IDR 162.0 million across 388 orders. Implication: add payment prompts but retain COD until conversion and completion behavior are measured.

## KPI Overview

| Metric | Result |
|---|---:|
| Total revenue | IDR 605.250 million |
| Orders | 1,500 |
| Average order value | IDR 403,500 |
| Median order value | IDR 285,472 |
| Home & Living revenue share | 35.7% |
| DKI Jakarta + Jawa Barat revenue share | 53.9% |
| Top 20% order revenue share | 50.5% |

## Channel and Regional Findings

- **Channel:** Tokopedia led revenue at IDR 163.5 million (27.0%), followed by Shopee at IDR 157.5 million (26.0%), TikTok Shop at IDR 142.5 million (23.5%), and WhatsApp Business at IDR 141.7 million (23.4%). Revenue was balanced enough that no channel was dominant.
- **Regional opportunity:** Banten had IDR 407.9 thousand AOV with 116 orders, below the median province order count of 131. Jawa Tengah had IDR 473.9 thousand AOV with 146 orders.
- **Payment:** QRIS was 392 orders and IDR 157.3 million. Bank Transfer was 367 orders and IDR 145.1 million. Virtual Account was 353 orders and IDR 140.8 million.

## Statistical Results

| Test | Comparison | Statistic | P-value | Effect size |
|---|---|---:|---:|---:|
| Kruskal-Wallis | Order value x category | 604.569582 | 1.59e-129 | epsilon-squared 0.401719 |
| Kruskal-Wallis | Order value x channel | 1.751764 | 0.625487 | epsilon-squared 0.000000 |
| Kruskal-Wallis | Order value x province | 7.067387 | 0.421898 | epsilon-squared 0.000045 |
| Chi-square | Category x channel | 11.353927 | 0.498855 | Cramer's V 0.050230 |
| Chi-square | Category x province | 22.859614 | 0.740034 | Cramer's V 0.061725 |
| Chi-square | Payment x province | 27.461965 | 0.156080 | Cramer's V 0.078120 |
| Chi-square | Payment x channel | 6.941983 | 0.643160 | Cramer's V 0.039277 |

The category result is statistically significant and has a large rank-based effect size. The remaining tests do not show statistically meaningful differences at the 0.05 level, and their effect sizes are negligible or weak.

## Recommendations

See `msme_recommendations.md` for the complete evidence, owner, expected effect, success KPI, and priority.

1. Protect and expand Home & Living.
2. Concentrate service on the top 20% of orders.
3. Prioritize Jakarta and West Java while testing selected high-AOV regions.
4. Reduce COD concentration gradually with payment prompts.
5. Use controlled, category-led tests across balanced channels.

## Appendix

### Data Quality

- 1,500 rows and 10 columns.
- 1,500 unique order IDs.
- No missing values.
- No duplicate rows.
- Order dates span 19 July to 16 October 2026 across 90 distinct dates.
- Every row satisfied `unit_price_idr x quantity = total_revenue_idr`.
- The enriched dataset preserves all 1,500 rows and adds ISO week, month, weekday, and order-value band.

### Definitions

- **AOV:** total revenue divided by order count.
- **Average selling price:** category revenue divided by units.
- **Units per order:** units divided by order count.
- **Bottom 20%:** the lowest 20% of order values.
- **Middle 60%:** order values between the 20th and 80th percentiles.
- **Top 20%:** order values at or above the 80th percentile.
- **COD share:** COD revenue divided by total revenue.

### Partial-Month Handling

July contains 13 observed dates and October contains 16 observed dates. Raw monthly totals were not compared directly. Month comparisons use revenue divided by observed distinct dates.

### Assumptions and Limitations

- No year-on-year or seasonality claim is made.
- No profit, margin, discount, fee, advertising, or cost conclusion is possible.
- No retention or lifetime-value conclusion is possible because customer IDs are absent.
- Ratings are compressed between 4.0 and 5.0, so small differences should not be overinterpreted.
- Correlation and cross-tabulation do not establish causation.
- Business action should be preceded by confirmation of whether the source is real transaction data or a sample/synthetic set.

## Acceptance Checklist

- [x] Totals reconcile with the analysis brief.
- [x] Every finding traces to a calculation or test.
- [x] Every recommendation links to a finding.
- [x] Partial months use average-daily revenue.
- [x] Limitations are stated.
- [x] The executive summary communicates the main message independently.
- [x] No unsupported profit, retention, seasonality, or causal claims are made.
