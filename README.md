# UPI Transaction Risk & Performance Analytics Dashboard

## Project Overview

This project is an end-to-end Business Intelligence solution built in Power BI to analyze digital payment transaction data.
The objective is to monitor platform reliability, identify fraud exposure, and understand behavioral patterns across users, banks, and transaction channels.

The dashboard is designed as a monitoring system rather than a static report — enabling quick detection of operational or risk anomalies.

---

## Business Questions Addressed

* Is the payment system operating reliably?
* Is fraud increasing over time?
* Which banks or channels carry higher exposure?
* Which user demographics are more vulnerable?
* What proportion of money is affected by fraud?

---

## Data Modeling Approach

A Star Schema model was implemented to ensure analytical correctness and performance.

Fact Table:
fact_transactions — transaction-level events

Dimension Tables:
Dim_Date — time intelligence
Dim_Bank — sender & receiver institutions
Dim_Device — device channel
Dim_Network — network type
Dim_Merchant — merchant category
Dim_State — geographic segmentation
Dim_Age_Group — demographic segmentation
Dim_Transaction_Type — payment type

Why Star Schema:
Separating dimensions prevents filter collision and ensures accurate ratio calculations such as fraud rate and success rate across slicers.

---

## Data Preparation

Performed using Power Query:

* Data type normalization
* Text standardization
* Timestamp-based time attributes
* Removal of inconsistent categorical values
* Derived weekend & hourly behavior attributes

Outlier detection and anomaly checks performed to preserve rare fraud signals.

---

## Key Metrics (DAX Measures)

Base Measures:
Total Transactions
Total Amount
Successful Transactions
Fraud Transactions

Derived KPIs:
Success Rate
Fraud Rate
Average Transaction Value
Money at Risk %
Monthly Growth Trends

Measures were designed as reusable semantic definitions to maintain a single source of truth across visuals.

---

## Dashboard Features

Executive Layer:
System health KPIs (Reliability & Risk indicators)

Trend Layer:
Monthly transaction volume and fraud monitoring with baseline comparison

Driver Analysis:
Risk segmentation across banks, merchant categories, and transaction channels

Behavior Analysis:
Demographic fraud exposure and channel-based vulnerability detection

Interactive Filters:
State, Device, Transaction Type, Bank, Date

---

## Key Insights

Fraud occurrence was low but not uniformly distributed.
Certain transaction channels showed higher exposure despite similar volumes.
User demographics and merchant categories revealed distinct risk patterns.
Operational stability does not guarantee financial safety — impact analysis is essential.

---

## Tools & Technologies

Power BI
Power Query
DAX
Data Modeling (Star Schema)
Analytical Dashboard Design

---

## Learning Outcomes

This project demonstrates the difference between building visual reports and designing analytical decision systems by combining data modeling, metric engineering, and storytelling.

---

## Author
Jyoti Gupta
LinkedIN: https://www.linkedin.com/in/jyotigupta-da/

[Your Name]
Aspiring Data Analyst | Business Intelligence Enthusiast
