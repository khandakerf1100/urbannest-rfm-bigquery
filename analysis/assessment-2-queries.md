# Assessment 2: customer behaviour, engagement and channels

Every query below is copied from my submitted query file, followed by the result it returned in BigQuery.

### Checking for Null values

### Customer data

```sql
SELECT
COUNTIF(ClientID IS NULL) AS null_client_ids,
COUNTIF(Age IS NULL) AS null_age,
COUNTIF(LoyaltyLevel IS NULL) AS null_loyalty,
COUNTIF(EmailScore IS NULL) AS null_emailscore,
COUNTIF(PromoResponsiveness IS NULL) AS null_promoresp
FROM `key-affinity-507705-j7.assignment2.Customers_2025`;
```

![BigQuery result](../images/results/a2-result-01.png)

### Transaction data

```sql
SELECT
COUNTIF(ClientID IS NULL) AS null_client_ids,
COUNTIF(PurchaseDate IS NULL) AS null_date,
COUNTIF(NetSales IS NULL) AS null_netsales,
COUNTIF(SatisfactionScore IS NULL) AS null_satisfaction,
COUNTIF(FulfilmentMethod IS NULL) AS null_fulfilment
FROM `key-affinity-507705-j7.assignment2.Transaction`;
```

![BigQuery result](../images/results/a2-result-02.png)

### Data Quality Check bt Outlier Detection (NetSales, ShippingFee, PromoDiscount)

```sql
SELECT
APPROX_QUANTILES(NetSales, 100) AS netsales_quantiles,
APPROX_QUANTILES(ShippingFee, 100) AS shipping_quantiles,
APPROX_QUANTILES(PromoDiscount, 100) AS discount_quantiles
FROM `key-affinity-507705-j7.assignment2.Transaction`;
```

![BigQuery result](../images/results/a2-result-03.png)

![BigQuery result](../images/results/a2-result-04.png)

### RFM Anlaysis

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

### Per-customer RFM scores and segments

![BigQuery result](../images/results/a2-result-05.png)

### Segment summary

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
monetary_score,
NTILE(5) OVER (ORDER BY recency_score DESC) AS recency_quintile,
NTILE(5) OVER (ORDER BY frequency_score ASC) AS frequency_quintile,
NTILE(5) OVER (ORDER BY monetary_score ASC) AS monetary_quintile
FROM rfm_scores
),
rfm_segments AS (
SELECT
ClientID,
monetary_score,
(recency_quintile + frequency_quintile + monetary_quintile) AS rfm_total,
CASE
WHEN (recency_quintile + frequency_quintile + monetary_quintile) >= 13 THEN 'Champions'
WHEN (recency_quintile + frequency_quintile + monetary_quintile) BETWEEN 10 AND 12 THEN 'Loyal Customers'
WHEN (recency_quintile + frequency_quintile + monetary_quintile) BETWEEN 7 AND 9 THEN 'Potential Loyalists'
WHEN (recency_quintile + frequency_quintile + monetary_quintile) BETWEEN 4 AND 6 THEN 'At Risk'
ELSE 'Lost'
END AS rfm_segment
FROM rfm_quintiles
),
segment_counts AS (
SELECT
rfm_segment,
COUNT(*) AS customers,
ROUND(AVG(rfm_total), 1) AS avg_score,
ROUND(AVG(monetary_score), 2) AS avg_total_spend
FROM rfm_segments
GROUP BY rfm_segment
),
total_customers AS (
SELECT COUNT(*) AS total FROM rfm_segments
)
SELECT
s.rfm_segment,
s.customers,
ROUND(SAFE_DIVIDE(s.customers, t.total)  100, 1) AS customer_share_pct,
s.avg_score,
s.avg_total_spend
FROM segment_counts s
CROSS JOIN total_customers t
ORDER BY s.avg_score DESC;
```

![BigQuery result](../images/results/a2-result-06.png)

### Q1. How do purchasing behaviours differ across customer age groups and loyalty levels?

```sql
WITH joined AS (
SELECT
c.ClientID,
CASE
WHEN c.Age < 25 THEN '<25'
WHEN c.Age BETWEEN 25 AND 34 THEN '25-34'
WHEN c.Age BETWEEN 35 AND 44 THEN '35-44'
WHEN c.Age BETWEEN 45 AND 54 THEN '45-54'
ELSE '55+'
END AS AgeGroup,
c.LoyaltyLevel,
t.TransactionID,
t.NetSales,
t.PromoDiscount,
t.PromoFlag,
t.PurchaseChannel,
t.SatisfactionScore
FROM `key-affinity-507705-j7.assignment2.Transaction` t
JOIN `key-affinity-507705-j7.assignment2.Customers_2025` c
ON t.ClientID = c.ClientID
),
group_agg AS (
SELECT
AgeGroup,
LoyaltyLevel,
COUNT(TransactionID) AS transaction_count,
COUNT(DISTINCT ClientID) AS customer_count,
ROUND(SUM(NetSales), 2) AS total_net_sales,
ROUND(AVG(NetSales), 2) AS avg_net_sales_per_txn,
ROUND(SAFE_DIVIDE(SUM(NetSales), COUNT(DISTINCT ClientID)), 2) AS avg_net_sales_per_customer,
ROUND(AVG(PromoDiscount), 2) AS avg_promo_discount,
ROUND(SAFE_DIVIDE(COUNTIF(PromoFlag), COUNT(*)), 3) AS promo_transaction_share,
ROUND(AVG(SatisfactionScore), 2) AS avg_satisfaction
FROM joined
GROUP BY AgeGroup, LoyaltyLevel
),
channel_rank AS (
SELECT
AgeGroup,
LoyaltyLevel,
PurchaseChannel,
ROW_NUMBER() OVER (
PARTITION BY AgeGroup, LoyaltyLevel
ORDER BY COUNT(*) DESC
) AS rn
FROM joined
GROUP BY AgeGroup, LoyaltyLevel, PurchaseChannel
)
SELECT
g.AgeGroup,
g.LoyaltyLevel,
g.transaction_count,
g.customer_count,
g.total_net_sales,
g.avg_net_sales_per_txn,
g.avg_net_sales_per_customer,
g.avg_promo_discount,
g.promo_transaction_share,
g.avg_satisfaction,
cr.PurchaseChannel AS dominant_channel
FROM group_agg g
JOIN channel_rank cr
USING (AgeGroup, LoyaltyLevel)
WHERE cr.rn = 1
ORDER BY g.AgeGroup, g.LoyaltyLevel;
```

![BigQuery result](../images/results/a2-result-07.png)

```sql
WITH joined AS (
SELECT c.ClientID, c.LoyaltyLevel, t.TransactionID, t.NetSales, t.SatisfactionScore
FROM `key-affinity-507705-j7.assignment2.Transaction` t
JOIN `key-affinity-507705-j7.assignment2.Customers_2025` c
ON t.ClientID = c.ClientID
)
SELECT
LoyaltyLevel,
COUNT(DISTINCT ClientID) AS customer_count,
COUNT(TransactionID) AS transaction_count,
ROUND(SAFE_DIVIDE(COUNT(TransactionID), COUNT(DISTINCT ClientID)), 1) AS avg_txns_per_customer,
ROUND(AVG(NetSales), 2) AS avg_spend_per_txn,
ROUND(SAFE_DIVIDE(SUM(NetSales), COUNT(DISTINCT ClientID)), 2) AS avg_spend_per_customer,
ROUND(AVG(SatisfactionScore), 2) AS avg_satisfaction
FROM joined
GROUP BY LoyaltyLevel
ORDER BY avg_spend_per_customer;
```

![BigQuery result](../images/results/a2-result-08.png)

### Q2. How do promotion responsiveness and email engagement relate to customer purchasing

```sql
WITH engagement AS (
SELECT
c.ClientID,
c.PromoResponsiveness,
NTILE(3) OVER (ORDER BY c.EmailScore) AS email_tertile,
t.TransactionID,
t.NetSales,
t.PromoFlag,
t.PromoDiscount,
t.SatisfactionScore
FROM `key-affinity-507705-j7.assignment2.Customers_2025` c
JOIN `key-affinity-507705-j7.assignment2.Transaction` t
ON c.ClientID = t.ClientID
),
engagement_labelled AS (
SELECT
,
CASE email_tertile
WHEN 1 THEN 'Low Email Engagement'
WHEN 2 THEN 'Medium Email Engagement'
WHEN 3 THEN 'High Email Engagement'
END AS EmailEngagementTier
FROM engagement
)
SELECT
PromoResponsiveness,
EmailEngagementTier,
COUNT(TransactionID) AS transaction_count,
COUNT(DISTINCT ClientID) AS customer_count,
ROUND(SUM(NetSales), 2) AS total_net_sales,
ROUND(AVG(NetSales), 2) AS avg_transaction_value,
ROUND(SAFE_DIVIDE(COUNTIF(PromoFlag), COUNT(*)), 3) AS promo_transaction_share,
ROUND(AVG(PromoDiscount), 2) AS avg_promo_discount,
ROUND(AVG(SatisfactionScore), 2) AS avg_satisfaction
FROM engagement_labelled
GROUP BY PromoResponsiveness, EmailEngagementTier
ORDER BY PromoResponsiveness, EmailEngagementTier;
```

![BigQuery result](../images/results/a2-result-09.png)

```sql
WITH joined AS (
SELECT c.ClientID, c.PromoResponsiveness, t.TransactionID, t.NetSales, t.PromoFlag, t.PromoDiscount, t.SatisfactionScore
FROM `key-affinity-507705-j7.assignment2.Customers_2025` c
JOIN `key-affinity-507705-j7.assignment2.Transaction` t
ON c.ClientID = t.ClientID
)
SELECT
PromoResponsiveness,
COUNT(DISTINCT ClientID) AS customer_count,
COUNT(TransactionID) AS transaction_count,
ROUND(SAFE_DIVIDE(COUNTIF(PromoFlag), COUNT(*)), 3) AS promo_transaction_share,
ROUND(AVG(PromoDiscount), 2) AS avg_discount,
ROUND(AVG(NetSales), 2) AS avg_spend_per_txn,
ROUND(AVG(SatisfactionScore), 2) AS avg_satisfaction
FROM joined
GROUP BY PromoResponsiveness
ORDER BY promo_transaction_share DESC;
```

![BigQuery result](../images/results/a2-result-10.png)

### Q3. Which channel, store, and fulfilment patterns reveal opportunities to improve sales and customer experience?

### Analysis by By outlet location

```sql
SELECT
OutletLocation,
COUNT(*) AS transaction_count,
ROUND(SUM(NetSales), 2) AS total_net_sales,
ROUND(AVG(NetSales), 2) AS avg_net_sales,
ROUND(SAFE_DIVIDE(COUNTIF(PromoFlag), COUNT(*)), 3) AS promo_transaction_share,
ROUND(AVG(SatisfactionScore), 2) AS avg_satisfaction
FROM `key-affinity-507705-j7.assignment2.Transaction`
GROUP BY OutletLocation
ORDER BY total_net_sales DESC;
```

![BigQuery result](../images/results/a2-result-11.png)

### Online vs In-Store comparison

```sql
SELECT
PurchaseChannel,
COUNT(*) AS transaction_count,
ROUND(SUM(NetSales), 2) AS total_net_sales,
ROUND(AVG(NetSales), 2) AS avg_net_sales,
ROUND(AVG(ShippingFee), 2) AS avg_shipping_fee,
ROUND(SAFE_DIVIDE(COUNTIF(PromoFlag), COUNT(*)), 3) AS promo_transaction_share,
ROUND(AVG(SatisfactionScore), 2) AS avg_satisfaction
FROM `key-affinity-507705-j7.assignment2.Transaction`
GROUP BY PurchaseChannel
ORDER BY PurchaseChannel;
```

![BigQuery result](../images/results/a2-result-12.png)

### Analysis By fulfilment method

```sql
SELECT
FulfilmentMethod,
COUNT(*) AS transaction_count,
ROUND(SUM(NetSales), 2) AS total_net_sales,
ROUND(AVG(NetSales), 2) AS avg_net_sales,
ROUND(AVG(ShippingFee), 2) AS avg_shipping_fee,
ROUND(SAFE_DIVIDE(COUNTIF(PromoFlag), COUNT(*)), 3) AS promo_transaction_share,
ROUND(AVG(SatisfactionScore), 2) AS avg_satisfaction
FROM `key-affinity-507705-j7.assignment2.Transaction`
WHERE FulfilmentMethod IS NOT NULL
GROUP BY FulfilmentMethod
ORDER BY total_net_sales DESC;
```

![BigQuery result](../images/results/a2-result-13.png)

