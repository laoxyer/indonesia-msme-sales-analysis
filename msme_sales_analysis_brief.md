# Analysis Brief: Indonesia MSME Sales Performance

**Source file:** `indonesia_msme_sales_dataset.csv`
**Prepared by:** Business Data Analysis
**Audience:** Business owner / management (assumed)

## 1. Role and objective

Act as a Senior Business Data Analyst with 10 years of experience. Turn the source CSV into a decision-ready report that answers: **where does revenue come from, what drives it, and what should the business do next?**

## 2. Data profile (verified)

1,500 orders, 10 columns, 19 July to 16 October 2026. No missing values, no duplicate rows, unique order IDs, and `unit_price_idr × quantity` equals `total_revenue_idr` in every row.

| Column | Description | Values |
|---|---|---|
| `order_id` | Order identifier | 1,500 unique |
| `order_date` | Order date | 90 days |
| `province` | Province of the order | 8 |
| `product_category` | Product group | 5 |
| `sales_channel` | Selling platform | Shopee, Tokopedia, TikTok Shop, WhatsApp Business |
| `unit_price_idr` | Price per unit (IDR) | 25,203 to 748,074 |
| `quantity` | Units per order | 1 to 5 |
| `total_revenue_idr` | Order revenue (IDR) | 25,203 to 3,404,925 |
| `customer_rating` | Rating | 4.0, 4.5, 4.8, 5.0 |
| `payment_method` | Payment type | QRIS, COD, Bank Transfer, Virtual Account |

## 3. Baseline figures (use to check your results)

| Metric | Value |
|---|---|
| Total revenue | IDR 605,250,712 |
| Orders | 1,500 |
| Average order value (AOV) | IDR 403,500 |
| Median order value | IDR 285,472 |
| Home & Living share of revenue | 35.7% |
| DKI Jakarta + Jawa Barat share | 53.9% |
| Top 20% of orders, share of revenue | 50.5% |

## 4. Business questions

1. **Trend:** How do daily and weekly revenue, orders and AOV move over the period?
2. **Category:** Which categories drive revenue, and is it through order count, price or quantity?
3. **Channel:** Do channels differ in AOV, category mix or rating?
4. **Region:** Which provinces lead, and which have high AOV but low order volume?
5. **Payment:** How does payment preference vary by province and channel? How much revenue depends on COD?
6. **Order value:** What characterizes the highest-value 20% of orders?
7. **Satisfaction:** Does rating differ by category, channel or province?

## 5. Method

1. Load the data, parse dates, and repeat the quality checks in section 2.
2. Add `week`, `month`, `day_of_week` and `order_value_band`.
3. Report revenue, orders, units, AOV and average rating for each dimension.
4. Cross-tabulate category × channel, category × province and payment × province.
5. Decompose revenue differences into order count × units per order × average selling price.
6. Test differences before calling them meaningful: Kruskal-Wallis for order value, chi-square for category and payment mix. Report effect size alongside p-values.
7. Flag high-value orders, but keep them in the totals unless proven erroneous.

## 6. Rules and limitations

- **Partial months:** July has 13 days and October 16. Compare average daily revenue, never raw monthly totals.
- **No year-on-year or seasonality claims:** 90 days is too short.
- **No profit claims:** there is no cost, discount, fee or ad spend data.
- **No retention or lifetime value analysis:** there is no customer ID.
- **Ratings are compressed** (all between 4.0 and 5.0), so small gaps should not be overinterpreted.
- **Correlation is not causation.**
- **Confirm provenance:** check whether this is real transaction data or a sample/synthetic set before anyone acts on the findings.

## 7. Deliverables

| Section | Content |
|---|---|
| Executive summary | Up to 5 findings, each with a number and its business implication |
| KPI overview | Headline metrics from section 3 |
| Visuals | Daily trend with 7-day average; revenue by category, channel and province; category × channel heatmap; order value distribution |
| Deep dive | Answers to the questions in section 4 |
| Recommendations | 3 to 5 actions with evidence, owner, expected effect, success KPI and priority |
| Appendix | Quality checks, definitions, statistical tests, assumptions |

## 8. Writing standard

- Lead with the conclusion, then the evidence.
- Write each chart title as the finding it shows.
- Format money as IDR, abbreviated consistently (for example, IDR 605.3 million).
- Separate facts, interpretations and hypotheses.
- If the data cannot answer a question, say so and name the data needed.

## 9. Acceptance criteria

- [ ] Totals reconcile with section 3.
- [ ] Every finding traces to a calculation.
- [ ] Every recommendation links to a finding.
- [ ] Partial months are handled correctly.
- [ ] Limitations are stated.
- [ ] A non-technical reader can grasp the main message from the executive summary alone.
