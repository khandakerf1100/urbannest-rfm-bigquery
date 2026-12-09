# UrbanNest: finding the customers who drive revenue (RFM segmentation in BigQuery)

**Deakin University · MIS784 Marketing Analytics · Trimester 2, 2026 · Individual project (Assessments 1 and 2)**

## About the company
UrbanNest is a fast-growing **omnichannel retailer** selling curated lifestyle products, home décor, personal wellness items and everyday essentials. Customers shop through an **online store, a network of metropolitan stores, or a mix of both**. The business runs a **four-tier loyalty program** (Bronze, Silver, Gold, Platinum), seasonal promotions, personalised email marketing and three online fulfilment options (Standard Delivery, Express Delivery, Click & Collect).

> UrbanNest is the case-study company set by the unit. The customer and transaction data was supplied by Deakin for the assessment, so it isn't published here.

**The data:** 2,860 customers and 23,750 transactions from 2025, linked by `ClientID`.

## The problem
UrbanNest faces growing competition in lifestyle retail and hired me as a marketing data analyst. The leadership team asked:

1. Which **product category** performed best in 2025?
2. Who are the **highest-value customers**, based on Recency, Frequency and Monetary (RFM) value?
3. How do **age, loyalty tier, promotion responsiveness, email engagement and shopping channel** affect spending and satisfaction?
4. What should **marketing and operations** do next?

## How I solved it
1. **Loaded both datasets into Google BigQuery** and checked for nulls and outliers before any analysis.
2. **Measured category performance:** distinct customers, transactions and average satisfaction per category.
3. **Built RFM scores in SQL.** Recency (days since last purchase), Frequency (number of purchases) and Monetary (total net sales), each split into quintiles with `NTILE(5)` and combined into an RFM code (for example 5-5-4).
4. **Turned the scores into segments.** In Assessment 1 these were four loyalty groups (Top, Growing, Standard, At-Risk). In Assessment 2 they were five value segments (Champions, Loyal Customers, Potential Loyalists, At Risk, Lost) based on the total RFM score.
5. **Joined customers to transactions** to compare loyalty tiers, age groups, promotion and email engagement, channels, stores and fulfilment methods on spend, frequency and satisfaction.
6. **Wrote two reports for leadership** with findings and recommendations.

## What the analysis found

### 1. Home Essentials is the top category
Home Essentials led on both reach and volume: **2,505 customers and 7,332 transactions**. Satisfaction was almost the same across categories (3.59 to 3.61), so category alone doesn't explain how happy customers are.

![Category performance in BigQuery](images/results/a1-result-05.png)

### 2. 46% of customers bring in 69% of revenue
![Champions and Loyal customers: 46% of customers, 69% of revenue](images/rfm-segments.png)

![RFM segment summary in BigQuery](images/results/a2-result-06.png)

**Champions (613) and Loyal Customers (702) are 46% of customers but bring in about $2.35M, roughly 69% of 2025 revenue.** At Risk and Lost customers (817 people, 29%) bring in only 12%.

### 3. The biggest group is the least satisfied
In Assessment 1, the RFM loyalty groups showed satisfaction rising step by step with value: **1,144 At-Risk customers**, the largest group, had the lowest satisfaction (3.49), while **163 Top Customers** scored 3.71.

![Loyalty groups and satisfaction in BigQuery](images/results/a1-result-12.png)

### 4. Loyalty is about how often people come back, not basket size
![Loyalty tiers: frequency vs spend per visit](images/loyalty-frequency.png)

Platinum customers spend **$2,361** on average against **$681** for Bronze, but almost the same **per visit** ($145 vs $141). The difference is frequency: **16.2 vs 4.8 transactions**.

![Loyalty tier results in BigQuery](images/results/a2-result-08.png)

### 5. Promotions drive visits, not satisfaction
Highly promotion-responsive customers used a promotion in **54.7%** of purchases (vs 20.0% for low), bought more often (9.1 vs 7.2 transactions) and produced **41% of revenue** from about 38% of customers. The **698 customers with high promotion and high email engagement** generated about **$958K, 28% of revenue**. Satisfaction, though, barely moved (3.57 to 3.60).

### 6. The most-used delivery option is the least liked
![Fulfilment method vs satisfaction](images/fulfilment-satisfaction.png)

Online brings in **57% of revenue** but has the lowest satisfaction of any channel (3.55 vs 3.64 in store). **Standard Delivery** handles 56% of online orders and scores lowest (3.52). Express Delivery scores highest (3.63) with the biggest average order ($150.77).

![Fulfilment results in BigQuery](images/results/a2-result-13.png)

## Recommendations
1. **Close the online delivery gap.** Promote Express Delivery at checkout and in emails, and fix what's letting Standard Delivery down (speed, delivery updates).
2. **Grow Potential Loyalists.** They are the largest segment (728 customers, $886 average spend vs $2,237 for Champions). Use email and promotion engagement to pick out the ones who are warming up, and encourage **more frequent visits**.
3. **Win back At-Risk customers** with personalised offers, service check-ins and feedback surveys, rather than treating them as lost.

## Tools
| Tool | Used for |
|---|---|
| **Google BigQuery (SQL)** | All data checks, joins and analysis: CTEs, window functions (`NTILE`, `ROW_NUMBER`), `CASE` segmentation, `APPROX_QUANTILES` |
| **Excel** | Checking outputs and building report tables |
| **Python (matplotlib)** | The summary charts on this page, drawn from the BigQuery results |

## The code
Every query is in this repository exactly as I wrote and submitted it.

- **[Assessment 1 walkthrough](analysis/assessment-1-queries.md):** each question, my query and the BigQuery result
- **[Assessment 2 walkthrough](analysis/assessment-2-queries.md):** data checks, RFM segments, then the three analysis questions
- Plain SQL files: [sql/01_category_and_rfm_segments.sql](sql/01_category_and_rfm_segments.sql) and [sql/02_customer_behaviour.sql](sql/02_customer_behaviour.sql)

**RFM quintiles and RFM code (Assessment 1):**
```sql
WITH RFM_SCORE AS (
SELECT
ClientID,
DATE_DIFF(CURRENT_DATE(), MAX(PurchaseDate), DAY) AS RECENCY_SCR,
COUNT(DISTINCT PurchaseDate) AS FREQUENCY_SCR,
SUM(NetSales) AS MONETARY_SCR
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
GROUP BY ClientID),
RFM_QUIN AS (
SELECT
ClientID,
NTILE(5) OVER (ORDER BY RECENCY_SCR DESC) AS R_score,
NTILE(5) OVER (ORDER BY FREQUENCY_SCR ASC) AS F_score,
NTILE(5) OVER (ORDER BY MONETARY_SCR ASC) AS M_score
FROM RFM_SCORE)
SELECT
ClientID,
R_score,
F_score,
M_score,
CONCAT(R_score, F_score, M_score) AS RFM_CODE
FROM RFM_QUIN
ORDER BY RFM_code DESC;
```

**RFM value segments (Assessment 2):**
```sql
WITH rfm_scores AS (
SELECT
ClientID,
DATE_DIFF(CURRENT_DATE(), MAX(PurchaseDate), DAY) AS recency_score,
COUNT(DISTINCT TransactionID) AS frequency_score,
SUM(NetSales) AS monetary_score
FROM `key-affinity-507705-j7.assignment2.Transaction`
GROUP BY ClientID
),
rfm_quintiles AS (
SELECT
ClientID,
recency_score,
frequency_score,
monetary_score,
NTILE(5) OVER (ORDER BY recency_score DESC) AS recency_quintile,
NTILE(5) OVER (ORDER BY frequency_score ASC) AS frequency_quintile,
NTILE(5) OVER (ORDER BY monetary_score ASC) AS monetary_quintile
FROM rfm_scores
),
rfm_segments AS (
SELECT
ClientID,
recency_score,
frequency_score,
monetary_score,
CONCAT(recency_quintile, frequency_quintile, monetary_quintile) AS rfm_cell,
(recency_quintile + frequency_quintile + monetary_quintile) AS rfm_total,
CASE
WHEN (recency_quintile + frequency_quintile + monetary_quintile) >= 13 THEN 'Champions'
WHEN (recency_quintile + frequency_quintile + monetary_quintile) BETWEEN 10 AND 12 THEN 'Loyal Customers'
WHEN (recency_quintile + frequency_quintile + monetary_quintile) BETWEEN 7 AND 9 THEN 'Potential Loyalists'
WHEN (recency_quintile + frequency_quintile + monetary_quintile) BETWEEN 4 AND 6 THEN 'At Risk'
ELSE 'Lost'
END AS rfm_segment
FROM rfm_quintiles
)
SELECT *
FROM rfm_segments
ORDER BY rfm_total DESC;
```

## Reports
- [Assessment 1 report (PDF)](report/UrbanNest_A1_Report.pdf): top category, RFM codes and loyalty groups
- [Assessment 2 report (PDF)](report/UrbanNest_A2_Report.pdf): segments, loyalty, engagement, channels and recommendations

## What I learned
- Window functions make segmentation **repeatable**: one query scores every customer.
- **Check labels against behaviour.** "Promotion responsive" really did mean more promotion use, but not higher satisfaction.
- **Revenue and satisfaction don't always move together.** The biggest channel can still give the weakest experience.
