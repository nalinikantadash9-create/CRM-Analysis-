# CRM-Analysis-
**End-to-end CRM analytics project** | Excel Power Query · MySQL · SQL · Tableau · Power BI

## 1. Project Title

**AXon Sales Pipeline Performance Analysis — Lead Analytics & Opportunity Performance**

## 2. Project Overview

This project analyzes AXon's Salesforce CRM exports to understand lead-generation effectiveness, sales-pipeline health, and revenue outcomes. The work transforms raw CRM extracts into cleaned analytical tables, validates business metrics in MySQL, and presents the results through two dashboard experiences:

- **Lead Analytics:** lead volume, conversion, source and industry performance, lead quality, and open-lead age.
- **Opportunity Performance:** deal stages, active/won/lost opportunities, win/loss rates, won revenue, and weighted pipeline forecasts.

The objective is to make CRM reporting more reliable by ensuring that dashboard KPIs reconcile to independently executed SQL calculations.


## 3. Business Problem Statement

AXon needs a clear view of how effectively its sales pipeline is performing and where sales and marketing teams should focus their efforts. Raw Salesforce exports contain inconsistent categories, text-formatted amounts and dates, missing values, and relationships that can cause incorrect aggregations.

The analysis addresses three business questions:

1. **Lead effectiveness:** Which lead sources and industries generate the strongest conversion outcomes?
2. **Opportunity health:** How many deals are open, won, or lost, and what are the major loss reasons?
3. **Revenue outcomes:** How much revenue has been won, and what is the probability-weighted value of the open pipeline?

## 4. Project Objectives

- Clean and standardize Salesforce CRM data for analysis.
- Build a relational MySQL data model for leads, opportunities, products, accounts, and users.
- Define business KPIs using transparent SQL calculations.
- Analyze lead conversion by source, industry, geography, and lead-quality measures.
- Evaluate opportunity stages, win/loss outcomes, close duration, and pipeline value.
- Build interactive dashboards in Power BI and Tableau.
- Validate dashboard totals and filtered results against SQL outputs.
- Translate findings into practical sales-process recommendations.

## 5. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Source-data review and Power Query transformation |
| Power Query | Cleaning, type conversion, standardization, and column selection |
| MySQL | Relational database, data loading, KPI calculations, and validation |
| SQL | DDL, ETL loading, KPI queries, data-quality checks, and QA |
| Power BI | Lead analytics and channel/region/lead-quality dashboards |
| Tableau | Opportunity performance dashboard |
| PowerPoint | Project documentation and presentation |

## 6. Dataset Description

The source is a Salesforce CRM export organized into five analytical tables. The project presentation documents the following row counts and table grains:

| Table | Model role | Rows | Raw columns | Grain |
|---|---:|---:|---:|---|
| Lead | Fact | 10,000 | 93 | One row per lead |
| Opportunity | Fact | 4,646 | 88 | One row per deal |
| Opportunity Product | Fact | 10,000 | 23 | One row per product line on a deal |
| Account | Dimension | 3,052 | 58 | One row per company |
| User | Dimension | 98 | 143 | One row per Salesforce user |

Lead records cover **July 2013 to December 2021**. A country-to-region mapping file was added to support regional analysis.

The cleaned MySQL model uses the tables `fact_lead`, `fact_opportunity`, `fact_opp_product`, `dim_account`, and `dim_user`.

## 7. Data Cleaning and Preparation

The documented ETL workflow is:

```text
Salesforce CSV exports
        |
        v
Excel Power Query
(clean, standardize, select columns, convert types)
        |
        v
Clean CSV files
        |
        v
MySQL database: axon_crm
        |
        v
SQL validation and KPI queries
        |
        v
Power BI and Tableau dashboards
```

Key preparation steps:

1. **Currency conversion:** Text-formatted monetary values (for example, `$54,805.00`) were converted to numeric values for 4,172 deal amounts. The 43 bracketed credit values were retained as negative amounts.
2. **Date conversion:** Text dates in `M/D/YYYY` format were converted to date fields, and `days_to_close` was calculated.
3. **Category standardization:** Lead-source variants were reduced from 27 spellings to 23 categories (19 rows fixed). Country variants were standardized from 129 spellings to 77 countries, and a region field was populated.
4. **Column reduction:** Only analysis-relevant fields were retained: Lead 93 → 11, Opportunity 88 → 19, Account 58 → 9, User 143 → 6, and Product 23 → 9.
5. **Missing-value handling:** Missing deal amounts were preserved as `NULL`, not converted to zero. There are 474 opportunities with no amount, including 14 won deals.
6. **Integrity decisions:** 123 opportunities (2.6%) without a matching account were retained and flagged. The 244 won opportunities with close dates earlier than creation dates were reported rather than silently changed.
7. **Conversion definition:** The converted flag identifies 1,033 converted leads; the status value alone identifies 907. The project uses the converted flag for the conversion KPI.

## 8. Exploratory Data Analysis (EDA)

The analysis explores:

- Lead volume and conversion rate by lead source.
- Conversion performance by industry, country, and region.
- Lead score and age of unconverted leads.
- Opportunity distribution across sales stages and stage groups.
- Won and lost deal outcomes, including recorded loss reasons.
- Won revenue and weighted versus unweighted open-pipeline value.
- Opportunity type and close-date trends.
- Average won-deal size and days to close.

The project findings highlight differences in lead-source and industry conversion performance, early-stage pipeline concentration, and avoidable loss categories.

## 9. Data Model and SQL Validation

The MySQL database is named `axon_crm`. The documented relationships are:

- `fact_opportunity.account_id` → `dim_account.account_id`
- `fact_opportunity.owner_id` → `dim_user.user_id`
- `fact_opp_product.opportunity_id` → `fact_opportunity.opportunity_id`
- `fact_lead.conv_opp_id` → `fact_opportunity.opportunity_id`

The product-line table is not used to aggregate opportunity revenue because deal amounts repeat across product rows and would inflate revenue (the presentation notes a 3.1× overstatement risk). Converted leads are counted against distinct opportunity IDs because 411 lead rows map to 375 distinct deals.

SQL QA checks include row counts, duplicate primary keys, orphan relationships, null amounts, business-rule consistency, date anomalies, total won revenue, and dashboard KPI reconciliation.

## 10. Dashboard and Visualizations

The project includes:

- **Power BI — AXon CRM Lead Analytics Dashboard:** lead-level KPIs and conversion analysis.
- **Power BI — Channel, Region & Lead Quality:** source, geography, and lead-quality views.
- **Tableau — CRM Analytics Opportunity Performance Dashboard:** opportunity pipeline, stage, revenue, and win/loss analysis.

Use the native `.pbix` and `.twbx` project files in their respective desktop applications. The workbook and presentation files are included as supporting project assets where repository size and licensing permit.

## 11. Key Performance Indicators (KPIs)

The following headline metrics are documented in the presentation and SQL KPI/QA scripts:

### Lead KPIs

| KPI | Validated value |
|---|---:|
| Total leads | 10,000 |
| Converted leads | 1,033 |
| Lead conversion rate | 10.33% |
| Expected revenue from converted leads | $65.06M |
| Average lead score | 1.56 |
| Average age of open leads | 503.2 days |

### Opportunity KPIs

| KPI | Validated value |
|---|---:|
| Total opportunities | 4,646 |
| Active opportunities | 1,272 |
| Total won revenue | $136.26M |
| Win rate (closed deals) | 42.77% |
| Loss rate (closed deals) | 57.23% |
| Average won deal size | $95,354 |
| Average days to close (won) | 99.4 days |
| Weighted open pipeline | $47.88M |
| Unweighted open pipeline (reference) | $247.48M |

**Metric definitions matter:** win and loss rates use closed opportunities as the denominator. Lead conversion uses the `is_converted` flag. Expected pipeline is probability-weighted (`expected_amount`), not the raw sum of open deal amounts.

## 12. Key Findings and Insights

1. **Lead source performance:** Inside Sales contributes 27.9% of leads but converts only 1.26%. Field Sales converts 28.25% and Website converts 23.05%.
2. **Industry performance:** Life Sciences has a 13.62% conversion rate. Safety and Security has the largest lead volume (5,357) but converts at 7.37%.
3. **Pipeline stage concentration:** 863 of 1,272 open opportunities (68%) are in the first two stages.
4. **Forecast interpretation:** The weighted open pipeline is $47.88M, materially below the $247.48M unweighted amount.
5. **Loss reasons:** 889 of 1,931 lost opportunities (46%) are classified as Non Responsive or Duplicate.

These are descriptive findings from the supplied project materials. Explanations such as slow follow-up or low lead quality are hypotheses to investigate, not proven causes.

## 13. Business Recommendations

- Review the Inside Sales lead journey, response times, qualification rules, and follow-up consistency.
- Prioritize effective Field Sales and Website lead channels while monitoring lead quality and acquisition cost.
- Study the practices and account characteristics associated with stronger Life Sciences conversion.
- Tighten qualification and targeting for high-volume, lower-converting Safety and Security leads.
- Create stage-progression actions for opportunities stalled in the first two stages.
- Use probability-weighted pipeline value for forecasting and keep unweighted pipeline visible only as a separate reference.
- Introduce duplicate detection and a structured follow-up cadence to address Non Responsive and Duplicate loss categories.
- Track these actions over time to test whether conversion, stage progression, and loss outcomes improve.

## 14. Project Conclusion

The project establishes an end-to-end CRM analytics workflow, from Salesforce exports and Power Query cleaning through MySQL modelling, SQL validation, and dashboard reporting in Power BI and Tableau. It provides a consistent view of lead conversion and opportunity performance, with documented treatment of missing values, duplicate relationships, and date anomalies.

The main business opportunities are to improve Inside Sales conversion, learn from higher-performing lead sources and industries, accelerate early-stage opportunities, and reduce losses associated with non-response and duplicate records. SQL-based reconciliation strengthens confidence that the dashboard KPIs reflect the underlying data and stated business definitions.


## 15. Author Information

**Project team (as credited in the supplied presentation):** Sunaina Balod, Venugopal Rao M, Deep Dadasaheb Kale, Madupu Sushmitha, and Nilima Gaikwad.

**GitHub portfolio owner / README maintainer:** replace the placeholders below with your own verified profile details before publishing.

- **Name:** `Nalinikanta Dash`
- **Role:**  Data Analyst
- **Technical skills:** Excel, Power Query, MySQL, SQL, Power BI, Tableau, data cleaning, EDA, KPI development, dashboarding, and data validation
- **LinkedIn:** `https://www.linkedin.com/in/nalinikantadash-740113188`
- **GitHub:** `https://github.com/nalinikantadash9-create`
- **Contact email :** `nalinikantadash9@gmail.com`

---

## Repository Structure (suggested)

```text
axon-sales-pipeline-analysis/
├── README.md
├── data/
│   ├── raw/                 # Add source data only if permitted
│   └── cleaned/             # Cleaned CSVs, if permitted
├── sql/
│   ├── 1.Creating Table (Database).sql
│   ├── 2. Load Data.sql
│   ├── 3.ETL Validation.sql
│   ├── 4. KPI Queries.sql
│   └── 5. QA Queries.sql
├── dashboards/
│   ├── lead-analytics/      # Power BI assets
│   └── opportunity/         # Tableau assets
├── presentation/
│   └── CRM Presentation.pptx
└── screenshots/
    ├── lead-dashboard.png
    ├── channel-region-quality.png
    └── opportunity-dashboard.png
```


