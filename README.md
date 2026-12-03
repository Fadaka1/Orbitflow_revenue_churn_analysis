# Orbitflow_revenue_churn_analysis

## Project Overview.

OrbitFlow is a fictional B2B workflow-automation SaaS company. It helps mid-market
and enterprise teams build, run, and monitor automated workflows, connect business
systems, and generate operational reports.

OrbitFlow sells subscription software through Starter, Growth, Scale, and Enterprise
plans. The company tracks product usage at the user and event level, manages recurring
subscriptions and billing, and provides customer support through email, chat, in-app
messaging, and phone.

## Project Overview.

OrbitFlow is a fictional B2B SaaS (Software-as-a-Service) company. This project analyzes subscription revenue, customer retention, account distribution, acquisition performance, and churn using a synthetic SaaS dataset.

The project involves developing an interactive Executive Dashboard in Microsoft Power BI to provide stakeholders with a consolidated view of business performance and key subscription metrics. 

The project translates raw business data into actionable insights, helping decision-makers understand revenue trends, identify customer segments contributing to revenue, evaluate acquisition channels, and monitor customer churn.

## Business Objective.

The primary objective of this project is to evaluate OrbitFlow's overall SaaS business performance and identify factors influencing revenue growth and customer retention.

The analysis focuses on the following business areas:

1. Revenue Performance: Monitor Monthly Recurring Revenue (MRR), Annual Recurring Revenue (ARR), and Average Revenue Per User (ARPU).

2. Customer Overview: Understand account distribution and subscription performance.

3. Customer Retention: Evaluate account churn, revenue churn, and churned MRR.

4. Revenue Segmentation: Identify revenue contributions across subscription plans, geographical regions, and industries.

5. Acquisition Performance: Analyze the contribution of different acquisition channels to ARR.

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

The raw dataset is attached to the OrbitFlow_Saas_Raw_Dataset_Folder.









