# Marketing Performance Dashboard

## Overview

This is a learning project based on a marketing analytics task. The interactive dashboard analyzes Facebook and Google campaigns, helping compare advertising spend, leads, and campaign performance across channels.

![Marketing Performance Dashboard](dashboard.png)

## Project Goal

The goal of this project is to compare Facebook and Google campaign results and explore the relationship between spend and leads.

## Tools

- **PostgreSQL** — data preparation and processing using SQL
- **DBeaver** — writing and running SQL queries
- **Tableau** — data visualization and interactive dashboard development

## Data Preparation

Data was prepared in PostgreSQL using DBeaver.
The preparation process included:
- Cleaning and processing the data
- Joining tables using SQL
- Creating a final dataset
- Exporting the dataset to CSV for use in Tableau

## Dashboard Overview

The dashboard includes KPI cards and four main visualizations.
### KPI Cards

- **Spend** — total advertising cost
- **Impressions** — number of times ads were shown
- **Clicks** — number of clicks on ads
- **Leads** — number of leads generated
- **CTR (Click-Through Rate)** — percentage of impressions that resulted in clicks
- **CPC (Cost Per Click)** — average cost of one click
- **CPL (Cost Per Lead)** — average cost of one lead
- **CPM (Cost Per Mille)** — cost per 1,000 impressions
- **ROMI (Return on Marketing Investment)** — value generated relative to marketing spend

### Visualizations

- **Metric Trend** — shows how the selected metric changes over time for Facebook and Google.
- **Spend vs Leads Analysis** — compares monthly spend and leads, and displays their correlation.
- **Campaign Ranking** — ranks campaigns by the selected metric.
- **Campaign Efficiency Analysis** — compares campaign spend and the selected metric. Point size represents the number of leads, and color indicates the platform.

### Filters and Interactivity

Users can filter the dashboard by date, source, campaign, ad set, and UTM campaign.

The metric selector allows users to explore different performance metrics. Selecting a campaign in the Campaign Efficiency Analysis chart filters the Metric Trend and Spend vs Leads Analysis charts.

## Key Metrics

- **Clicks to Leads Conversion** — percentage of clicks that resulted in leads
- **Reach to Leads Conversion** — percentage of reached users who became leads

## Key Findings

- Spend and the number of leads show a positive relationship, with a correlation of about 0.78. This does not prove that higher spend directly causes more leads.
- Facebook has a lower CPL than Google, while Google has a higher click-to-lead conversion rate.
- Campaign results vary: Lookalike generates the largest share of leads, while Expansion accounts for a large share of spend and has a high CPL.

## Project Link

[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/hanna.dementii/viz/MarketingPerformanceDashboard_17956321255310/MarketingPerformanceDashboard)

