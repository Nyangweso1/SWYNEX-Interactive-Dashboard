Telco Customer Churn Dashboard

An interactive Power BI dashboard that explores why customers leave a telecom company and which customers are most at risk.

Author: Prudence Nyangweso

Dashboard preview

Overview

The dashboard analyses 7,043 customers to show who churns, how much revenue is at risk, and which factors drive churn. Overall, 1,869 customers (26.5%) churned.

Dataset
File: cleaned_telco_churn_1.csv
Rows: 7,043 customers, 21 columns
Includes: demographics (gender, senior citizen, partner, dependents), account details (tenure, contract, payment method, paperless billing), services (phone, internet, security, support, streaming), monthly and total charges, and the churn flag.
Dashboard pages
Page	What it shows
Overview	KPI cards (total customers, churned customers, churn rate, average monthly charge, revenue at risk), churn split, churn by contract, payment method and tenure group, and a customer table
Churn Drivers	Churn by internet service, add-on services (security, backup, support, streaming) and monthly charge band
Customer Profile	Churn by gender, partner, dependents, multiple lines and paperless billing, a contract × internet service heat map, and an at-risk customer list

Slicers for contract, internet service, payment method, gender and senior status are synced across all pages.

Key insights
Contract type matters most: month-to-month customers churn at about 42.7%, against 2.8% for two-year contracts.
Fiber optic customers churn the most: about 41.9%, versus 19.0% for DSL.
Payment method: electronic check users churn more than customers on automatic payments.
Support and security: customers without online security or tech support churn more.
Household: customers without a partner (33.0%) or dependents (31.3%) churn more.
Gender is not a driver (26.9% female, 26.2% male).
Data model and measures

Helper columns: Senior Label, Churn Flag, Tenure Group, Charge Band.

Key DAX measures:

DAX
Total Customers = COUNTROWS ( 'cleaned_telco_churn' )
Churned Customers = CALCULATE ( COUNTROWS ( 'cleaned_telco_churn' ), 'cleaned_telco_churn'[Churn] = "Yes" )
Churn Rate % = DIVIDE ( [Churned Customers], [Total Customers] )
Monthly Revenue at Risk = CALCULATE ( SUM ( 'cleaned_telco_churn'[MonthlyCharges] ), 'cleaned_telco_churn'[Churn] = "Yes" )

An unpivoted Services table (customer ID, churn, service, status) powers the add-on services chart, related to the main table by customerID.

How to use
Install Power BI Desktop.
Open Telco_Customer_Churn_Dashboard.pbix.
If prompted, point the data source to cleaned_telco_churn_1.csv (Home → Transform data → Data source settings).
Use the slicers to filter, and click a chart element to cross-filter the others.
Repository contents
├── Telco_Customer_Churn_Dashboard.pbix
├── cleaned_telco_churn_1.csv
├── images/
│   └── overview.png
└── README.md
Tools

Power BI Desktop, DAX, Power Query.
