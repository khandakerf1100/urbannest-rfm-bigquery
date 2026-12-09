# UrbanNest: which customers drive revenue? (RFM segmentation in BigQuery SQL)

**Deakin MIS784 Marketing Analytics · Trimester 2, 2026 · Individual project**
**Tools:** Google BigQuery (SQL) · Excel

**In one line:** I scored 2,860 customers on Recency, Frequency and Monetary value in SQL and found that **46% of customers earn 69% of revenue**, that loyalty comes from **visiting more often, not spending more per visit**, and that the **most-used delivery option has the lowest satisfaction**.

![Champions and Loyal customers: 46% of customers, 69% of revenue](images/rfm-segments.png)

## The business problem
UrbanNest is an omnichannel retailer (online and physical stores). Leadership wanted to know:
- **Which customers matter most** for revenue?
- How do **age, loyalty tier, promotions, email engagement and shopping channel** shape spending and satisfaction?
- What should marketing and operations **do differently**?

## My role
Individual project. I wrote all of the SQL, ran the analysis in Google BigQuery, built the tables and wrote the report and recommendations.

## Approach
1. **Checked data quality first:** nulls in key columns and outliers (using `APPROX_QUANTILES` on sales, shipping fees and discounts).
2. **Joined 23,750 transactions to 2,860 customers** on `ClientID`.
3. **RFM scoring with window functions.** Each customer got a 1 to 5 score for Recency, Frequency and Monetary value using `NTILE(5)`. The total score (3 to 15) placed them in one of five segments: Champions, Loyal Customers, Potential Loyalists, At Risk and Lost.
4. **Compared groups on what they actually do,** not just their labels: loyalty tier, promotion responsiveness, email engagement, channel and fulfilment method, measured on spend, frequency and satisfaction.

```sql
-- Score every customer 1-5 on Recency, Frequency and Monetary value
WITH rfm_scores AS (
  SELECT ClientID,
         DATE_DIFF(CURRENT_DATE(), MAX(PurchaseDate), DAY) AS recency,
         COUNT(DISTINCT TransactionID)                      AS frequency,
         SUM(NetSales)                                      AS monetary
  FROM `project.dataset.Transaction`
  GROUP BY ClientID
),
rfm_quintiles AS (
  SELECT ClientID, monetary,
         NTILE(5) OVER (ORDER BY recency DESC)  AS r,
         NTILE(5) OVER (ORDER BY frequency ASC) AS f,
         NTILE(5) OVER (ORDER BY monetary ASC)  AS m
  FROM rfm_scores
)
SELECT ClientID, r + f + m AS rfm_total,
       CASE WHEN r + f + m >= 13            THEN 'Champions'
            WHEN r + f + m BETWEEN 10 AND 12 THEN 'Loyal Customers'
            WHEN r + f + m BETWEEN 7 AND 9   THEN 'Potential Loyalists'
            WHEN r + f + m BETWEEN 4 AND 6   THEN 'At Risk'
            ELSE 'Lost' END                  AS rfm_segment
FROM rfm_quintiles;
```

## Key findings

### 1. A small group drives most of the revenue
| Segment | Customers | Share of customers | Avg total spend | Share of revenue |
|---|---|---|---|---|
| Champions | 613 | 21% | $2,237 | **40%** |
| Loyal Customers | 702 | 25% | $1,393 | **29%** |
| Potential Loyalists | 728 | 25% | $886 | 19% |
| At Risk | 602 | 21% | $571 | 10% |
| Lost | 215 | 8% | $284 | 2% |

**Champions and Loyal Customers are 46% of customers but bring in about $2.35M, 69% of 2025 revenue.** At Risk and Lost customers are 29% of the base but only 12% of revenue.

### 2. Loyalty is about how often people come back, not how much they spend each time
![Loyalty tiers: frequency vs spend per visit](images/loyalty-frequency.png)

Platinum customers spend **3.5x more in total** than Bronze ($2,361 vs $681), but almost exactly the same **per visit** ($145 vs $141). The difference is frequency: **16.2 vs 4.8 transactions**. Satisfaction also rises with tier (3.41 → 3.77).

### 3. Promotions drive visits, not happiness
- Highly promotion-responsive customers used a promotion in **55%** of purchases (vs 20% for low), and bought more often (9.1 vs 7.2 transactions).
- They are about 38% of customers but **41% of revenue**.
- **698 customers with high promotion AND high email engagement** generated about **$958K, 28% of revenue**.
- But satisfaction was the same at every level (3.57 to 3.60). Promotions bring people back. They don't make them happier.

### 4. The most-used delivery option is the least liked
![Fulfilment method vs satisfaction](images/fulfilment-satisfaction.png)

Online brings in **57% of revenue** but has the **lowest satisfaction** of any channel (3.55 vs 3.64 in store). The cause is **Standard Delivery**: it handles 56% of online orders and scores lowest (3.52). Express Delivery scores highest (3.63) and has the biggest average order ($151).

## Recommendations
1. **Fix the online delivery experience.** Promote Express Delivery at checkout and in emails, and find out why Standard Delivery disappoints (speed, delivery updates). It touches the most customers, so it has the biggest impact.
2. **Grow Potential Loyalists into Loyal customers.** They are the largest segment (728 customers, $886 average spend vs $2,237 for Champions). Use the email and promotion data UrbanNest already has to find the ones whose engagement is rising, and target them with personalised offers that encourage **more frequent visits**, since frequency is what separates the tiers.

## Files
| File | What's in it |
|---|---|
| [sql/01_category_and_rfm_segments.sql](sql/01_category_and_rfm_segments.sql) | Assessment 1: category performance, RFM scores and codes, loyalty groups |
| [sql/02_customer_behaviour.sql](sql/02_customer_behaviour.sql) | Assessment 2: data checks, RFM segments, loyalty and age, promotions and email, channel and fulfilment |
| [report/UrbanNest_A1_Report.pdf](report/UrbanNest_A1_Report.pdf) | Assessment 1 report: top categories, RFM codes and loyalty groups |
| [report/UrbanNest_A2_Report.pdf](report/UrbanNest_A2_Report.pdf) | Assessment 2 report: segments, loyalty, engagement, channels and recommendations |
| [images/](images/) | Charts made from the BigQuery results |

The course datasets (customers and transactions) were provided by the unit, so they are not included.

## What I learned
- **Window functions** (`NTILE`, `OVER`) make segmentation simple and repeatable in SQL.
- **Check labels against behaviour.** "Promotion responsive" really did mean more promotion use, but not higher satisfaction, so a label alone could mislead.
- **Revenue and satisfaction don't always move together.** The biggest channel can still be the weakest experience.
