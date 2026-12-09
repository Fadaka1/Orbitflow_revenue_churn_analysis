# Orbitflow_revenue_churn_analysis

## Project Overview.

OrbitFlow is a fictional B2B workflow-automation SaaS company. It helps mid-market
and enterprise teams build, run, and monitor automated workflows, connect business
systems, and generate operational reports.

OrbitFlow sells subscription software through Starter, Growth, Scale, and Enterprise
plans. The company tracks product usage at the user and event level, manages recurring
subscriptions and billing, and provides customer support through email, chat, in-app
messaging, and phone.



## Business Objective.

The primary objective of this project is to evaluate OrbitFlow's SaaS business performance, explain why recurring revenue has declined since its April 2026 peak, and identify where revenue is most exposed so that retention and growth actions can be prioritized.


The analysis answers five business questions:

1. Revenue Performance: Is recurring revenue growing or shrinking? Track MRR, ARR and ARPA, and measure the movement from the April 2026 peak ($2.32M) to December 2026 ($1.79M).
   
2. Customer Base: How large is the account base, and how much revenue does each account generate on average?

3. Customer Retention: How much is being lost to churn? Evaluate account churn rate, revenue churn rate and churned MRR, and compare account churn with revenue churn to see which customers are leaving.

4. Revenue Segmentation and Risk: Where does revenue come from, and where is it most exposed? Break down MRR by plan tier, region and industry, and estimate revenue at risk by industry using each industry's churn rate.

5. Acquisition Performance: Which channels bring in revenue, and how reliable is that revenue? Analyze ARR and estimated revenue at risk by acquisition channel to identify concentration and retention-quality issues.


Outcome: a prioritized set of recommendations to protect high-value segments, reduce churn, diversify acquisition and restart growth.


## Data Source and Dataset.

## 1. Data Source.

The dataset used for this project is a synthetic dataset generated using Artificial Intelligence (AI) to simulate the operational activities of a fictional Business-to-Business (B2B) Software-as-a-Service (SaaS) company, OrbitFlow.

The dataset was designed to represent realistic SaaS business operations, including customer account management, subscription activities, billing transactions, product usage, user engagement, and customer support interactions.

Unlike datasets obtained from actual business operations or publicly available databases, the OrbitFlow dataset was artificially generated for analytical and educational purposes. It does not represent the actual financial or operational performance of an existing company.

The synthetic data provides a structured environment for exploring business performance, developing analytical queries, identifying customer behavior patterns, and demonstrating the application of data analytics and business intelligence tools.

## 2. Dataset Overview.

The dataset consists of six CSV files, each representing a different aspect of OrbitFlow's business operations.

The six datasets contain a combined total of **20,215 records and 61 columns**.

| Dataset | Number of Records | Number of Columns |
|---|---:|---:|
| saas_accounts | 1,200 | 12 |
| saas_billing_transactions | 3,000 | 8 |
| saas_product_events | 10,100 | 13 |
| saas_subscription_periods | 1,715 | 9 |
| saas_support_tickets | 1,200 | 12 |
| saas_users | 3,000 | 7 |
| **Total** | **20,215** | **61** |

## 3. Dataset Description.

### A. saas_accounts

This dataset contains 1,200 customer account records and provides information about OrbitFlow's customer base.

It includes account identifiers, company names, industry classifications, geographical regions, subscription plans, signup dates, acquisition channels, purchased seats, account status, churn dates, and customer health scores.

**Purpose of analysis:**
- Customer segmentation and distribution.
- Account acquisition analysis.
- Customer retention and churn analysis.
- Customer health assessment.
- Revenue segmentation by industry and geographical region.

### B. saas_billing_transactions

This dataset contains 3,000 billing transaction records associated with customer accounts and subscription periods.

It includes transaction identifiers, account identifiers, subscription period references, invoice dates, transaction amounts in USD, payment statuses, payment methods, and overdue payment days.

**Purpose of analysis:**
- Billing and payment performance.
- Successful, failed, and refunded transactions.
- Revenue collection analysis.
- Payment method distribution.
- Identification of overdue payments.

### C. saas_product_events

This dataset contains 10,100 product usage event records capturing user interactions with the OrbitFlow platform.

The dataset includes event identifiers, account and user references, session identifiers, event timestamps, event types, feature names, access sources, device types, session duration, error codes, number of events per session, and session outcomes.

**Purpose of analysis:**
- Product adoption and user engagement.
- Feature utiliZation analysis.
- User activity patterns.
- Session performance.
- Identification of product errors and usage challenges.

### D. saas_subscription_periods

This dataset contains 1,715 subscription period records representing the subscription history of customer accounts.

It includes subscription period identifiers, account references, subscription plan tiers, purchased seats, monthly recurring revenue (MRR), subscription start and end dates, subscription statuses, and billing cycles.

**Purpose of analysis:**
- Monthly Recurring Revenue (MRR) analysis.
- Subscription performance and revenue trends.
- Subscription plan distribution.
- Monthly and annual billing analysis.
- Subscription lifecycle and churn analysis.

### E. saas_support_tickets

This dataset contains 1,200 customer support ticket records documenting customer service interactions.

It includes ticket identifiers, account and user references, ticket creation dates, issue categories, priority levels, ticket statuses, resolution times, resolution dates, support channels, customer messages, and related product features.

**Purpose of analysis:**
- Customer support performance.
- Ticket volume and issue categorization.
- Support resolution time analysis.
- Identification of recurring customer challenges.
- Assessment of customer service effectiveness.

### F. saas_users

This dataset contains 3,000 user records associated with OrbitFlow customer accounts.

It includes user identifiers, account references, user creation dates, user roles, license types, onboarding completion status, and active user indicators.

**Purpose of analysis:**
- User distribution across customer accounts.
- User role and license analysis.
- Onboarding performance.
- User activity and engagement.
- Assessment of account-level product adoption.

Raw Dataset [https://github.com/Fadaka1/Orbitflow_revenue_churn_analysis/tree/main/OrbitFlow_Saas_Raw_Dataset_Folder/Orbiflow_Saas_Project_Dataset]

Cleaned Dataset [https://github.com/Fadaka1/Orbitflow_revenue_churn_analysis/tree/main/Cleaned_Orbitflow_saas_Dataset_Folder]


## Tools Used.

- Microsoft Excel: Used extensively for data cleaning and preparation, including handling missing values, identifying blank cells, standardizing text fields, correcting formatting inconsistencies, and performing initial data-quality checks

Cleaning followed one rule: no rows were deleted, and no values were invented. Missing values were kept, labelled "Unknown" or flagged. Business-rule conflicts were flagged and not overwritten. The six tables keep their original row counts and keys (1,200 accounts, 1,715 subscription periods, 3,000 billing transactions, 10,100 events, 1,200 tickets and 3,000 users).

 - SQL Server Management Studio (SSMS): Used to import and validate datasets through duplicate checks, NULL checks, Account_ID verification, data consistency checks, and other SQL-based data-quality assessments.


SQL View: 'dbo.vw_account_current_sub'

Purpose


This code returns one row per account, joined to that account's latest active subscription period. It is the SQL equivalent of the 'account_current_sub' sheet built in Excel, and it provides the base for MRR, ARR and churn analysis.


Code 1

```sql
CREATE OR ALTER VIEW dbo.vw_account_current_sub AS
WITH latest AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY Account_ID
                                 ORDER BY Period_Start_Date DESC) AS rn
    FROM dbo.[OrbitFlow_saas_subs_periods$]
    WHERE Period_Status = 'Active'
)
SELECT a.*,
       l.Subscription_Period_ID,
       l.Plan_Tier AS Current_Plan,
       l.Seats     AS Current_Seats,
       l.Billing_Cycle,
       CASE WHEN a.Account_Status = 'Churned' THEN 0 ELSE ISNULL(l.MRR,0) END AS Current_MRR,
       CASE WHEN a.Account_Status = 'Churned' AND l.MRR IS NOT NULL THEN 1 ELSE 0 END AS Status_Conflict
FROM dbo.[OrbitFlow_saas_accounts$] a
LEFT JOIN latest l ON a.Account_ID = l.Account_ID AND l.rn = 1;
GO
```

### **Column Descriptions**

| Column          | Meaning                                                                                                          |
| --------------- | ---------------------------------------------------------------------------------------------------------------- |
| Current_Plan    | The plan the account is currently subscribed to                                                                  |
| Current_Seats   | The number of seats on the account                                                                               |
| Billing_Cycle   | How often the account is billed                                                                                  |
| Current_MRR     | Monthly recurring revenue for the account. Set to 0 for churned accounts or those without an active subscription |
| Status_Conflict | Identifies accounts marked as churned but still showing an active subscription with MRR|


Code 2   Creating the Master Account View

``` sql

/* ============================================================
   STEP 2: MASTER JOIN, one row per account
   Child tables are aggregated BEFORE joining so rows never multiply.
   Use this single view as the Power BI source.
   ============================================================ */
CREATE OR ALTER VIEW dbo.vw_account_master AS
WITH tix AS (
    SELECT Account_ID,
           COUNT(*) AS Tickets,
           SUM(CASE WHEN Priority IN ('P1','P2') THEN 1 ELSE 0 END) AS High_Priority_Tickets,
           SUM(CASE WHEN Ticket_Status = 'Open' THEN 1 ELSE 0 END)  AS Open_Tickets,
           AVG(CAST(Resolution_Hours AS FLOAT)) AS Avg_Resolution_Hours
    FROM dbo.[OrbitFlow_saas_support_tickets$]
    WHERE Account_ID IS NOT NULL
    GROUP BY Account_ID
),
bill AS (
    SELECT Account_ID,
           COUNT(*) AS Invoices,
           SUM(CASE WHEN Payment_Status = 'Failed' THEN 1 ELSE 0 END)           AS Failed_Payments,
           SUM(CASE WHEN Payment_Status = 'Failed' THEN Amount_USD ELSE 0 END)  AS Failed_Amount_USD,
           MAX(Days_Overdue) AS Max_Days_Overdue
    FROM dbo.[OrbitFlow_saas_billing_trns$]
    GROUP BY Account_ID
),
usr AS (
    SELECT Account_ID,
           COUNT(*) AS Users,
           SUM(CAST(Is_Active_User AS INT)) AS Active_Users
    FROM dbo.[saas_users$]
    GROUP BY Account_ID
),
ev AS (
    SELECT Account_ID,
           COUNT(*) AS Events,
           COUNT(DISTINCT Session_ID) AS Sessions,
           SUM(CASE WHEN NULLIF(Error_Code,'') IS NOT NULL THEN 1 ELSE 0 END) AS Error_Events
    FROM dbo.[OrbitFlow_saas_prod_event$]
    WHERE Account_ID IS NOT NULL
    GROUP BY Account_ID
)
SELECT s.*,
       ISNULL(t.Tickets,0) AS Tickets, ISNULL(t.High_Priority_Tickets,0) AS High_Priority_Tickets,
       ISNULL(t.Open_Tickets,0) AS Open_Tickets, t.Avg_Resolution_Hours,
       ISNULL(b.Invoices,0) AS Invoices, ISNULL(b.Failed_Payments,0) AS Failed_Payments,
       ISNULL(b.Failed_Amount_USD,0) AS Failed_Amount_USD, ISNULL(b.Max_Days_Overdue,0) AS Max_Days_Overdue,
       ISNULL(u.Users,0) AS Users, ISNULL(u.Active_Users,0) AS Active_Users,
       ISNULL(e.Events,0) AS Events, ISNULL(e.Sessions,0) AS Sessions, ISNULL(e.Error_Events,0) AS Error_Events
FROM dbo.vw_account_current_sub s
LEFT JOIN tix  t ON s.Account_ID = t.Account_ID
LEFT JOIN bill b ON s.Account_ID = b.Account_ID
LEFT JOIN usr  u ON s.Account_ID = u.Account_ID
LEFT JOIN ev   e ON s.Account_ID = e.Account_ID;
GO
```


The master view brings together account information from the current subscription view, support tickets, billing transactions, user activity and product events.

Before joining the tables, each child table was grouped by Account_ID to calculate the required metrics. This prevents duplicate records when an account has multiple tickets, invoices, users or product events.

The following metrics were derived:

- Support: Total tickets, high-priority tickets, open tickets and average resolution time.
- Billing: Total invoices, failed payments, failed payment amounts and maximum days overdue.
- User Activity: Total users and active users.
- Product Events: Total events, unique sessions and error events.

The aggregated results were then joined to the current subscription view using LEFT JOINs. This ensures that all accounts are retained, including those without records in the supporting tables.

NULL values in the count and financial columns were replaced with 0 using ISNULL, while average resolution hours remains NULL where no support tickets exist.

The resulting view, vw_account_master, provides one row per account and serves as the main data source for the Power BI dashboard.

### Validate

   ```sql
     -- VALIDATE: expect 1200 rows, 1200 distinct accounts, MRR about 10,237,603
SELECT COUNT(*) AS Rows_, COUNT(DISTINCT Account_ID) AS Accounts, SUM(Current_MRR) AS Total_MRR
FROM dbo.vw_account_master;
   ```

- Power Query: Used within Power BI for data transformation and manipulation, including data type adjustments, creation of categorical groups, and sorting columns.

- Power BI: Used for data modelling, data analysis, DAX calculations, KPI development, visualizations, and interactive dashboard development.

Orbitflow_Saas_Data_Model [https://github.com/Fadaka1/Orbitflow_revenue_churn_analysis/tree/main/Orbitflow_saas_data_model_Images]


Dax_Measures

``` Dax

- Total MRR (Total MRR = SUM ( Accounts[Current_MRR] )
```

```
- ARPA = DIVIDE ( [Total MRR], [Paying Accounts] )
```

```
- ARR = [Total MRR] * 12
```

```
Total Accounts = COUNTROWS ( Accounts )
```

```
Churn Rate % = DIVIDE ( [Churned Accounts], [Total Accounts] )

````
```
Churned MRR = 
SUMX (
    FILTER ( Accounts, Accounts[Account_Status] = "Churned" ),
    VAR LastStart = CALCULATE ( MAX ( Subscriptions[Period_Start_Date] ) )
    RETURN
        CALCULATE (
            SUM ( Subscriptions[MRR] ),
            Subscriptions[Period_Start_Date] = LastStart
        )
)
```

```
Revenue Churn % = 
DIVIDE([Churned MRR], [Total MRR] + [Churned MRR])
```

### Orbitflow Revenue Risk Dashboard

[https://github.com/Fadaka1/Orbitflow_revenue_churn_analysis/tree/main/Orbitflow_Saas_Dashboard_Image]



## Data Limitations and Analytical Considerations

The following limitations were identified during data validation and analysis. They should be considered when interpreting the findings and understanding the scope of the analysis.

### 1. Dataset and Data Quality
- The dataset is synthetic; therefore, the findings demonstrate the analytical approach and should not be interpreted as actual business performance.
- Some accounts have an 'Unknown' industry value in the source data. These values were retained rather than assigning unsupported classifications.
- 43 subscription periods have unusually high seat counts, which may influence account-level revenue metrics.
- Some events and support tickets have no associated account or user identifier. These records were excluded from account-level analysis.

### 2. Churn Data Limitations
- Of the 158 churned accounts, 61 have no recorded churn date. Consequently, time-based churn analysis covers only 97 accounts.
- 99 of the 158 churned accounts have no recorded plan, limiting the reliability of plan-level churn comparisons.
- Churn rate represents a snapshot of account status rather than churn measured over a defined period. It should not be compared directly with monthly or annual churn rates.
- 59 churned accounts still have an active subscription period. 'Account_Status' was treated as the source of truth for identifying churned accounts.
- Churned accounts still have active users recorded in the users table. User records were not treated as evidence of an active customer subscription.

### 3. Customer Health and Product Usage
- Health score is available as a single snapshot, with no historical records. Therefore, changes in customer health before churn cannot be assessed.
- Product event data covers only 11.6% of accounts, and just 16 churned accounts have recorded usage data. This limits the reliability and scope of product adoption and usage-based churn analysis.

### 4. Revenue and Financial Analysis
- No cost data is available; therefore, profitability, Customer Acquisition Cost (CAC), and Customer Lifetime Value (LTV) cannot be calculated.
- Subscription MRR and billing invoice amounts are stored in separate tables and were not reconciled. They should therefore be treated as separate financial measures.
- The 10 largest accounts contribute approximately 52% of current MRR, making headline MRR and Average Revenue Per Account (ARPA) sensitive to revenue concentration among these accounts.


## Major Insights

1. MRR peaked in April 2026 and has declined since.
 - MRR grew steadily from January 2023 and peaked at $2,323,793 in April 2026
 - By December 2026 it had fallen to $1,786,845, a loss of $536,948 (-23.1%) in eight months, roughly 3% per month.
 - December is also below the roughly $2M level reached in mid-2025, so the business has lost more than its 2026 gains.
 - A steady monthly decline points to ongoing leakage (churn or downgrades) rather than one large loss. The monthly bridge in Section 6 will confirm this.

2. Revenue is concentrated in Enterprise.
 - Enterprise generates $5.7M (about 56%) of MRR. Scale and Growth each contribute $1.9M, and Starter $0.8M.
 - Losing a handful of Enterprise accounts would hurt far more than losing many Starter accounts.
 - Among the 59 churned accounts with a recorded plan, no Enterprise slice appears in churned MRR (Starter $141K, Growth $141K, Scale $62K). This is encouraging but not conclusive, because 99 of 158 churned accounts have no plan recorded.

3. Account churn is higher than revenue churn.
 - Account churn is 13.17% while revenue churn is 7.51%.
 - Churned accounts averaged about $5.3K MRR versus $9.8K ARPA for the base, so churn is concentrated in smaller accounts.
 - This is better than losing large accounts, but it still means many customers leave.


4. Churn is highest in some of the largest industries.

| Industry | MRR | Churn Rate | Estimated Revenue at Risk |
|---|---|---|---|
| Manufacturing | $2.1M | 17.46% | $0.37M |
| E-commerce | $2.0M | 14.18% | $0.28M |
| Professional Services | $1.4M | 12.50% | $0.17M |
| Software | $1.3M | 10.82% | $0.14M |
| Education | $0.6M | 16.47% | $0.10M |
| Healthcare | $0.5M | 14.75% | $0.07M |
| Public Sector | $0.2M | 21.05% | $0.03M |

5. Five industries churn above the 13.17% average.
   
Public Sector, Manufacturing, Education, Healthcare and E-commerce.
Manufacturing and E-commerce are the two largest industries by MRR and both churn above average. Together they hold about $0.65M, roughly 47% of estimated revenue at risk.

Public Sector has the highest churn rate, but with only $0.2M in MRR it points more to a customer fit problem than a revenue risk.

Professional Services and Software rank third and fourth in dollar exposure. Their churn rates are not high, but they bring in a lot of revenue, so even a small loss adds up.


6. Revenue is dependent on two acquisition channels.

Outbound Sales ($40M ARR) and Organic Search ($33M ARR) are the biggest contributors, together accounting for about 59% of total ARR. Event ($5M) and Community ($3M), though, make up only a small share.

Even though it brings in less ARR, Organic Search has a higher estimated revenue at risk ($0.40M) than Outbound Sales ($0.35M). That suggests a potentially higher churn rate among Organic Search customers, though this should be read with the caution mentioned below.


| Acquisition Channel | ARR | Est. Revenue at Risk | Implied Churn Rate |
|---|---:|---:|---:|
| Outbound Sales | $40M | $0.35M | 10–11% |
| Organic Search | $33M | $0.40M | 14–15% |
| Paid Ads | $18M | $0.20M | 13% |
| Product Hunt | $12M | $0.08M | 8% |
| Partner Referral | $12M | $0.17M | 17% |
| Event | $5M | $0.04M | 10% |
| Community | $3M | $0.04M | 16% |


Partner Referral ($0.17M at risk on $12M ARR) and Community ($0.04M on $3M ARR) also have relatively high revenue exposure compared with the ARR they generate.

7. Balanced regional mix.
   
APAC leads with $3.1M, followed by North America ($2.6M), LATAM ($2.5M) and EMEA ($2.1M). No single region dominates, so geography doesn’t look like the main risk. EMEA is the smallest, but the dashboard doesn’t show whether that’s because there are fewer accounts, lower ARPA, or higher churn.

8. Data quality is itself a finding.

- 99 of 158 churned accounts (63%) have no plan recorded. They account for $484K of the $831K churned MRR (58.23%), so plan-level churn is indicative only.
- Unknown industry holds about $0.7M of MRR ($714,772) across 70 accounts. Its 8.57% churn rate (6 churned accounts) is well below the 13.17% overall rate and cannot be trusted.
- Channel-level revenue at risk sums to about $1.28M versus $1.40M by industry, which may reflect accounts with no recorded channel.
- Unrecorded values were kept as "Unknown" rather than guessed or removed, so totals still match the overall KPIs.


## Recommendations.

## Prioritized by revenue impact and ease of action.
- Priority 1: Protect Manufacturing and E-commerce
These two industries hold about 40% of MRR and about 47% of estimated revenue at risk.
Assign customer success owners and run quarterly business reviews for the accounts in these industries.
Review onboarding, usage and support history of churned accounts in both segments to find common causes.
- Illustrative impact: cutting the exposure in these two industries by 20% would retain about $0.13M MRR, roughly $1.56M ARR. This is a scenario with assumed inputs, not a forecast.
- Priority 2: Build an early-warning system for churn
Use the product events, tickets and billing data already in the SQL layer to flag at-risk accounts: falling active users, rising ticket volume or resolution times, overdue invoices.
Trigger a customer success outreach when an account crosses a health threshold.
Starting with Enterprise and the top two industries gives the best return per hour of effort.
- Priority 3: Ring-fence Enterprise revenue
Because Enterprise is about 56% of MRR, give these accounts executive sponsors, renewal tracking 90 days ahead, and multi-year renewal incentives.
Track Enterprise churn separately once plan data is complete.
- Priority 4: Review acquisition quality, not just volume
Compare churn rate by channel, not only ARR. Organic Search, Partner Referral and Community look weaker on retention than their size suggests.
Check whether high-churn industries come disproportionately from a single channel. If so, tighten targeting at the source.
Keep investing in Outbound Sales and Organic Search, but test growth in lower-churn channels such as Product Hunt and Event before shifting budget.
- Priority 5: Restart expansion revenue
Target Growth and Scale accounts for upgrades, and build a clear Starter-to-Growth upgrade path, since Starter is the smallest tier at $0.8M.
Expansion revenue offsets churn without needing new customers.
- Priority 6: Reassess Public Sector and Education
Public Sector (21.05%) and Education (16.47%) churn well above average but carry small MRR ($0.2M and $0.6M).
Investigate whether the cause is budget cycles, product fit or support gaps before investing in more acquisition there.
- Priority 7: Fix data capture at the source
Make plan tier, industry and acquisition channel mandatory at signup and billing.
Back-fill the 99 churned accounts with no plan recorded so segment analysis is reliable.


## Conclusion.

OrbitFlow has an overall churn rate of 13.17%, although the impact varies considerably across industries.

Manufacturing stands out as the largest revenue exposure, with $2.1M in MRR, a churn rate of 17.46% and approximately $0.37M in revenue at risk. E-commerce also presents a notable exposure, with $0.28M at risk against $2.0M in MRR and a 14.18% churn rate.

Public Sector records the highest churn rate at 21.05%, but its MRR is relatively small at $0.2M. This makes customer retention a concern, although its direct revenue impact is lower. Professional Services and Software also rank among the leading industries by revenue at risk, largely because of their substantial MRR rather than unusually high churn.

There are some data limitations to consider when interpreting these results. Of the 158 churned accounts, 99 have no recorded plan, making plan-level churn comparisons indicative rather than conclusive. In addition, approximately $0.7M in MRR is associated with accounts classified under 'Unknown' industry. Although this segment has a reported churn rate of 8.57%, the missing industry information limits what can be concluded from it.

Missing and unclassified values were retained rather than guessed or removed, ensuring that the reported totals remain consistent with the overall KPIs.


### Going Forward.

- Investigate why Manufacturing accounts are leaving, since it carries the largest revenue exposure.
- Review whether Public Sector customers are a good fit for the product before investing in retaining them.
- Fix data capture for industry, plan and channel at the source so future churn analysis can be segmented reliably.




 
































