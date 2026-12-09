<img src="images/urbannest-logo.png" alt="UrbanNest" height="60">

# UrbanNest: customer value and behaviour analysis in BigQuery

> 🎓 **Academic project** · Deakin University · **MIS784 Marketing Analytics** · Trimester 2, 2026 · Individual work
> Two connected analyses of the same retailer: **Analysis 1** finds the most valuable customers with RFM segmentation, and **Analysis 2** explains what drives their spending and satisfaction.

| | Analysis 1: Category & RFM Segmentation | Analysis 2: Customer Behaviour & Loyalty Drivers |
|---|---|---|
| **Focus** | Top category and RFM segmentation | Customer behaviour, engagement and channels |
| **Key result** | 1,144 At-Risk customers are the largest and least satisfied group | 46% of customers bring in 69% of revenue |
| **Deliverables** | [Queries + results](analysis/analysis-1-category-and-rfm.md) · [Report](report/Analysis-1_Category-and-RFM-Segmentation.pdf) | [Queries + results](analysis/analysis-2-customer-behaviour.md) · [Report](report/Analysis-2_Customer-Behaviour-and-Loyalty-Drivers.pdf) |

## About the company
UrbanNest is a fast-growing **omnichannel retailer** selling curated lifestyle products, home décor, personal wellness items and everyday essentials. Customers shop through an **online store, a network of metropolitan stores, or a mix of both**. The business runs a **four-tier loyalty program** (Bronze, Silver, Gold, Platinum), seasonal promotions, personalised email marketing and three online fulfilment options (Standard Delivery, Express Delivery, Click & Collect).

UrbanNest faces growing competition in lifestyle retail, and in both analyses I act as its **marketing data analyst**, answering questions from the leadership team.

> UrbanNest is the case-study company set by the unit. The customer and transaction data (2,860 customers, 23,750 transactions in 2025) was supplied by Deakin for the unit, so it isn't published here. The logo is used for illustration only; this project is not affiliated with or endorsed by any real company named UrbanNest.

---

## Analysis 1: Category & RFM Segmentation

### The problem
Leadership asked four questions:
1. Which **product category** performed best in 2025?
2. Who are the **highest-value customers**, based on Recency, Frequency and Monetary value?
3. Segment customers into **RFM quintiles** and give each an RFM code (for example 5-5-4).
4. Ask and answer **one original question** that adds a new marketing insight.

### How I solved it
1. Checked the transaction data for nulls in the key columns.
2. Counted distinct customers, transactions and average satisfaction for each category.
3. Calculated Recency (days since last purchase), Frequency (purchase days) and Monetary value (total net sales) for every customer.
4. Split each measure into quintiles with `NTILE(5)` and joined them into an RFM code.
5. **My original question:** can the RFM codes be turned into simple loyalty groups, and how satisfied is each group? I grouped customers into Top, Growing, Standard and At-Risk and compared satisfaction.

### Results
**Home Essentials was the top category:** 2,505 customers and 7,332 transactions. Satisfaction was almost the same across categories (3.59 to 3.61).

![Category performance in BigQuery](images/results/a1-result-05.png)

**Satisfaction rises with customer value, and the biggest group is the least satisfied.** 1,144 At-Risk customers had the lowest satisfaction (3.49), while 163 Top Customers scored 3.71.

![Loyalty groups and satisfaction in BigQuery](images/results/a1-result-12.png)

### Recommendations
- **Win-back campaign for At-Risk customers:** personalised offers, service check-ins and feedback surveys, instead of treating them as lost.
- **Survey Top and At-Risk customers** to find what separates them, and use that to lift satisfaction.

### Code: RFM quintiles and RFM code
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

### Code: my original question (loyalty groups and satisfaction)
```sql
WITH RFM_SCORE AS (
SELECT
ClientID,
DATE_DIFF(CURRENT_DATE(), MAX(PurchaseDate), DAY) AS RECENCY_SCR,
COUNT(DISTINCT PurchaseDate) AS FREQUENCY_SCR,
SUM(NetSales) AS MONETARY_SCR,
AVG(SatisfactionScore) AS avg_customer_satisfaction
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
GROUP BY ClientID),
RFM_QUIN AS (
SELECT
ClientID,
avg_customer_satisfaction,
NTILE(5) OVER (ORDER BY RECENCY_SCR DESC) AS R_score,
NTILE(5) OVER (ORDER BY FREQUENCY_SCR ASC) AS F_score,
NTILE(5) OVER (ORDER BY MONETARY_SCR ASC) AS M_score
FROM RFM_SCORE)
SELECT
CASE
WHEN R_score = 5 AND F_score = 5 AND M_score = 5 THEN 'Top Customer'
WHEN R_score >= 4 AND F_score >= 3 THEN 'Growing Customer'
WHEN R_score <= 2 THEN 'At-Risk Customer'
ELSE 'Standard Customer'
END AS CUST_LOYALTY_GROUP,
COUNT(DISTINCT ClientID) AS customer_count,
ROUND(AVG(avg_customer_satisfaction), 2) AS avg_satisfaction
FROM RFM_QUIN
GROUP BY CUST_LOYALTY_GROUP
ORDER BY customer_count DESC;
```

📄 [All Analysis 1 queries with results](analysis/analysis-1-category-and-rfm.md) · [Analysis 1 report (PDF)](report/Analysis-1_Category-and-RFM-Segmentation.pdf) · [SQL file](sql/01_category_and_rfm_segments.sql)

---

## Analysis 2: Customer Behaviour & Loyalty Drivers

### The problem
Leadership wanted to understand how **age, loyalty tier, promotion responsiveness, email engagement and shopping channel** affect what customers buy and how satisfied they are:
- **Q1.** How does purchasing differ across age groups and loyalty levels?
- **Q2.** How do promotion responsiveness and email engagement relate to purchasing?
- **Q3.** Which channel, store and fulfilment patterns show chances to improve sales and customer experience?

### How I solved it
1. Checked both datasets for nulls, and for outliers with `APPROX_QUANTILES`.
2. Joined 23,750 transactions to 2,860 customers on `ClientID`.
3. Built **five RFM value segments** (Champions, Loyal Customers, Potential Loyalists, At Risk, Lost) from the total RFM score.
4. Compared loyalty tiers, age groups, promotion and email engagement tiers, stores, channels and fulfilment methods on spend, frequency and satisfaction, reading engagement and sales measures together.

### Results
**46% of customers bring in 69% of revenue.** Champions (613) and Loyal Customers (702) generate about $2.35M. At Risk and Lost customers (817 people, 29%) bring in only 12%.

![Champions and Loyal customers: 46% of customers, 69% of revenue](images/rfm-segments.png)

![RFM segment summary in BigQuery](images/results/a2-result-06.png)

**Loyalty is about how often people come back, not basket size.** Platinum customers spend $2,361 on average against $681 for Bronze, but almost the same per visit ($145 vs $141). The difference is frequency: 16.2 vs 4.8 transactions.

![Loyalty tiers: frequency vs spend per visit](images/loyalty-frequency.png)

![Loyalty tier results in BigQuery](images/results/a2-result-08.png)

**Promotions drive visits, not satisfaction.** Highly promotion-responsive customers used a promotion in 54.7% of purchases (vs 20.0% for low), bought more often (9.1 vs 7.2 transactions) and produced 41% of revenue from about 38% of customers. The 698 customers with high promotion and high email engagement generated about $958K, 28% of revenue. Satisfaction barely moved (3.57 to 3.60).

**The most-used delivery option is the least liked.** Online brings in 57% of revenue but has the lowest satisfaction of any channel (3.55 vs 3.64 in store). Standard Delivery handles 56% of online orders and scores lowest (3.52). Express Delivery scores highest (3.63) with the biggest average order ($150.77).

![Fulfilment method vs satisfaction](images/fulfilment-satisfaction.png)

![Fulfilment results in BigQuery](images/results/a2-result-13.png)

### Recommendations
1. **Close the online delivery gap.** Promote Express Delivery at checkout and in emails, and fix what's letting Standard Delivery down.
2. **Grow Potential Loyalists** (728 customers, $886 average spend vs $2,237 for Champions). Use email and promotion engagement to find the ones who are warming up, and encourage more frequent visits.

### Code: RFM value segments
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

📄 [All Analysis 2 queries with results](analysis/analysis-2-customer-behaviour.md) · [Analysis 2 report (PDF)](report/Analysis-2_Customer-Behaviour-and-Loyalty-Drivers.pdf) · [SQL file](sql/02_customer_behaviour.sql)

---

## Tools
| Tool | Used for |
|---|---|
| **Google BigQuery (SQL)** | All data checks, joins and analysis: CTEs, window functions (`NTILE`, `ROW_NUMBER`), `CASE` segmentation, `APPROX_QUANTILES` |
| **Excel** | Checking outputs and building report tables |
| **Python (matplotlib)** | The summary charts on this page, drawn from the BigQuery results |

## Repository contents
```
analysis/   each question with my query and the BigQuery result
sql/        the same queries as plain .sql files
images/     BigQuery result screenshots and summary charts
report/     both analysis reports (PDF)
```

## What I learned
- Window functions make segmentation **repeatable**: one query scores every customer.
- **Check labels against behaviour.** "Promotion responsive" really did mean more promotion use, but not higher satisfaction.
- **Revenue and satisfaction don't always move together.** The biggest channel can still give the weakest experience.
