# Assessment 1: category performance and RFM segmentation

Every query below is copied from my submitted query file, followed by the result it returned in BigQuery.

Introduction: This report examines UrbanNest's 2025 customer and transaction data to identify the most successful product categories, segment customers by value using RFM analysis, and uncover an original insight that connects loyalty tier to satisfaction.

Findings are translated into evidence-based recommendations to strengthen customer engagement and sales performance.

### Section 1

### 1. Identify UrbanNest’s top-performing product category in 2025.

```sql
##Checking for Null values in selcted columns
SELECT COUNT(*) as null_count
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
WHERE ClientID IS NULL OR PurchaseDate IS NULL OR Category IS NULL;
```

![BigQuery result](../images/results/a1-result-01.png)

### The number of distinct customers who made a purchase

```sql
SELECT
Category,
COUNT(DISTINCT ClientID) AS DIST_CUSTOMERS,
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
Group by category
order by DIST_CUSTOMERS DESC
```

![BigQuery result](../images/results/a1-result-02.png)

### The total number of distict transaction

```sql
SELECT
Category,
COUNT(DISTINCT TransactionID) AS DIST_Transactions,
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
Group by category
order by DIST_Transactions DESC
```

![BigQuery result](../images/results/a1-result-03.png)

### The average customer satisfaction score (where available)

```sql
SELECT
Category,
ROUND(AVG(SatisfactionScore),3) AS AVG_SCORE
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
WHERE EXTRACT(YEAR FROM PurchaseDate) = 2025
GROUP BY Category
ORDER BY AVG_SCORE DESC
```

![BigQuery result](../images/results/a1-result-04.png)

### Total Category Performance

```sql
SELECT
Category,
COUNT(DISTINCT ClientID) AS DIST_CUSTOMERS,
COUNT(DISTINCT TransactionID) AS DIST_Transactions,
ROUND(AVG(SatisfactionScore),3) AS AVG_SCORE
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
WHERE EXTRACT(YEAR FROM PurchaseDate) = 2025
GROUP BY Category
ORDER BY DIST_Transactions DESC
```

![BigQuery result](../images/results/a1-result-05.png)

### 2. Determine who UrbanNest's highest-value customers are based on their transaction history

```sql
##Checking for Null values in selcted columns
SELECT COUNT(*)
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
WHERE ClientID IS NULL OR PurchaseDate IS NULL OR NetSales IS NULL;
```

![BigQuery result](../images/results/a1-result-06.png)

### Recency: How recently the customer made their most recent purchase

```sql
SELECT
ClientID,
DATE_DIFF(CURRENT_DATE(), MAX(PurchaseDate), DAY) AS RECENCY_score,
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
GROUP BY ClientID
ORDER BY recency_score ASC
```

![BigQuery result](../images/results/a1-result-07.png)

### Frequency: How often the customer has made purchases

```sql
SELECT
ClientID,
COUNT(DISTINCT PurchaseDate) AS FREQUENCY_SCR,
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
GROUP BY ClientID
ORDER BY FREQUENCY_SCR DESC
```

![BigQuery result](../images/results/a1-result-08.png)

### Monetary: The total amount the customer spent on UrbanNest

```sql
SELECT
ClientID,
ROUND (SUM(NetSales),3) AS MONETARY_SCR
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
GROUP BY ClientID
ORDER BY MONETARY_SCR DESC
```

![BigQuery result](../images/results/a1-result-09.png)

### Total RFM analysis

```sql
SELECT
ClientID,
DATE_DIFF(CURRENT_DATE(), MAX(PurchaseDate), DAY) AS RECENCY_SCR,
COUNT(DISTINCT PurchaseDate) AS FREQUENCY_SCR,
ROUND (SUM(NetSales),3) AS MONETARY_SCR
FROM `assignment-1-mkt-analysis.ASS1MKTANALYSIS.URBANNET_TRANSACTIONS`
GROUP BY ClientID
```

![BigQuery result](../images/results/a1-result-10.png)

### 3. Segment customers using RFM-based quintiles and generate an RFM code for each customer.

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

![BigQuery result](../images/results/a1-result-11.png)

### 4. Can we label each customer into a simple loyalty group in order of the RFM codes and how many customers fall into each group with their average satisfaction score per group ?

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

![BigQuery result](../images/results/a1-result-12.png)

The critaria that has been set to identify the loyalty groups.

| Group             | R range             | F range | M range | What it means                                                                                                                              |
|-----------------------|-------------------------|-------------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Top Customer      | 5                       | 5           | 5           | Made purchase most recently, most often, spent the most                                                                                        |
| Growing Customer  | 4–5                     | 3–5         | any (1–5)   | Recent buyers with decent-to-high frequency, regardless of spend level these customers are actively engaging right now                         |
| At-Risk Customer  | 1–2                     | any (1–5)   | any (1–5)   | Customers that havent haven't purchased in a long time even if they used to buy often and spend a lot (F=5, M=5), a low R alone puts them here |
| Standard Customer | 3, or (R>=4 with F<3) | varies      | varies      | The catch-all moderate customers who don't cleanly fit the patterns above                                                                      |

```sql
Recommendation
```

### “Win back” re-engaement campaigns

- With 1,144 customers (the largest segment) sitting at the lowest satisfaction score, UrbanNest should launch a targeted re-engagement campaign (personalised offers, service check-ins, feedback surveys) aimed specifically at this group, rather than treating them as already lost.

### Survey the top and lower tier customers–

- Urban net should run a survey on the top tier customers and the customers who are risk to find out whats been the differentiating factor for them and to engage to increase their satisfaction score

- The insights we will get will help us to reduce churn increase transaction rate and inprove overall satisfaction score of the average consumers

