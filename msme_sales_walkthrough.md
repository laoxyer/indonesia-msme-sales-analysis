# Indonesia MSME Sales Analysis - Step-by-Step Walkthrough

This walkthrough processes the analysis one stage at a time. Do not ask for the next step unless you see its call below.

## Source and rule

- Brief: `msme_sales_analysis_brief.md`
- Dataset: `indonesia_msme_sales_dataset.csv`
- Run only the step you explicitly call.
- Pause after every step and wait for a result before continuing.

## Step 1 - Confirm scope

**Call:** `Go step 1`

**Actions**

1. Confirm that the brief and source CSV are present.
2. Confirm the required deliverables and working folder.
3. State the first analysis stage.

**Stop condition:** The source files and scope are confirmed.

---

## Step 2 - Data quality and baseline checks

**Call:** `Go step 2`

**Actions**

1. Load the source CSV.
2. Parse `order_date` as a date.
3. Verify row count, columns, date range, missing values, duplicates, unique order IDs, and revenue calculation.
4. Reconcile:
   - Total revenue: IDR 605,250,712
   - Orders: 1,500
   - AOV: IDR 403,500
   - Median order value: IDR 285,472
   - Home & Living share: 35.7%
   - DKI Jakarta + Jawa Barat share: 53.9%
   - Top 20% revenue share: 50.5%

**Do not do yet:** Create fields, make charts, or write recommendations.

**Output:** A short quality and reconciliation report.

**Stop condition:** Every baseline result matches or any discrepancy is explicitly reported.

---

## Step 3 - Create derived fields

**Call:** `Go step 3`

**Actions**

1. Add `week`.
2. Add `month`.
3. Add `day_of_week`.
4. Add `order_value_band`.
5. Preserve all 1,500 original rows.

**Do not do yet:** Draw conclusions or start broader analysis.

**Output:** A transformed dataset or a clear description of the derived-field rules.

**Stop condition:** All derived fields are created and validated.

---

## Step 4 - KPI overview and trend analysis

**Call:** `Go step 4`

**Actions**

1. Calculate daily revenue, orders, and AOV.
2. Calculate weekly revenue, orders, and AOV.
3. Add a 7-day rolling revenue average.
4. Compare average daily revenue for each month.
5. Do not compare raw July or October totals because the months are partial.

**Output:** Headline KPIs and finding-led trend tables or charts.

**Stop condition:** The trend section is complete with limitations stated.

---

## Step 5 - Category, channel, and region analysis

**Call:** `Go step 5`

**Actions**

1. Rank categories by revenue, orders, units, AOV, and average rating.
2. Decompose category revenue differences using order count x units per order x average selling price.
3. Analyze AOV, category mix, and rating by channel.
4. Rank provinces by revenue and orders.
5. Identify provinces with high AOV but low order volume.
6. Create category x channel and category x province cross-tabs.

**Output:** Category, channel, province, and heatmap findings.

**Stop condition:** All relevant dimensions are covered and each finding has a traceable calculation.

---

## Step 6 - Payment and satisfaction analysis

**Call:** `Go step 6`

**Actions**

1. Create payment x province and payment x channel cross-tabs.
2. Calculate COD revenue and COD's share of total revenue.
3. Compare average rating by category.
4. Compare average rating by channel.
5. Compare average rating by province.
6. Keep rating gaps cautious because ratings are compressed from 4.0 to 5.0.

**Output:** Payment preference, COD exposure, and satisfaction findings.

**Stop condition:** The payment and rating results are complete without causal claims.

---

## Step 7 - Statistical testing

**Call:** `Go step 7`

**Actions**

1. Use Kruskal-Wallis to test whether order-value distributions differ across groups.
2. Use chi-square tests for category mix and payment mix differences.
3. Report p-values with a practical effect size.
4. Describe whether differences are statistically meaningful and practically meaningful.

**Output:** Test names, hypotheses, p-values, effect sizes, sample interpretation, and limitations.

**Stop condition:** Statistical conclusions do not overstate correlation or causation.

---

## Step 8 - Visuals and deep-dive answers

**Call:** `Go step 8`

**Actions**

1. Create the required charts:
   - Daily revenue with a 7-day average
   - Revenue by category
   - Revenue by channel
   - Revenue by province
   - Category x channel heatmap
   - Order-value distribution
2. Write chart titles as conclusions, not generic labels.
3. Answer the seven brief questions:
   - Trend
   - Category
   - Channel
   - Region
   - Payment
   - High-value orders
   - Satisfaction

**Writing rule:** Lead with the conclusion, then show the evidence.

**Output:** A complete visual and deep-dive section.

**Stop condition:** The result is readable by a non-technical business reader.

---

## Step 9 - Recommendations

**Call:** `Go step 9`

**Actions**

For 3 to 5 recommendations, define:

1. The evidence-linked finding.
2. Recommended action.
3. Suggested owner.
4. Expected effect.
5. Success KPI.
6. Priority.

**Do not claim:** Profit gains, guaranteed lift, or causal impact.

**Output:** A prioritized action table.

**Stop condition:** Every recommendation links directly to a finding.

---

## Step 10 - Executive summary and appendix

**Call:** `Go step 10`

**Actions**

1. Write up to five executive findings.
2. Put a number and business implication in every finding.
3. Recheck all acceptance criteria.
4. Add the appendix:
   - Quality checks
   - Definitions
   - Statistical tests
   - Assumptions
   - Missing information
5. State that the source provenance must be confirmed before action.

**Output:** Final decision-ready report or report structure.

**Stop condition:** All acceptance criteria are checked.

---

## Acceptance checklist

- [ ] Totals reconcile with the brief.
- [ ] Every finding traces to a calculation.
- [ ] Every recommendation links to a finding.
- [ ] Partial months use average-daily comparisons.
- [ ] Limitations are stated.
- [ ] Executive summary is understandable alone.
- [ ] No profit, retention, YoY, seasonality, or causal claims exceed the data.
