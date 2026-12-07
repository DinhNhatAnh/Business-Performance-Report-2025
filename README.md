# BUSINESS PERFORMANCE REPORT 2025

### Retail Sales & Operations Analysis | Financial Year 2025

A Power BI portfolio project analyzing the performance of a simulated omnichannel retail business across **Sales, Marketing, Customers, Products, Finance, and Operations**. The goal is to connect revenue growth with profitability, cash-flow resilience, and supply-chain performance, then translate the findings into practical business decisions.

> **Project type:** Personal portfolio project  
> **Role:** Data Analyst  
> **Tool:** Power BI  
> **Reporting period:** January–December 2025 (FY2025)  
> **Data:** Fully simulated; it does not represent an actual company.

---

## Project at a Glance

| Metric | Result |
|---|---:|
| Net Sales | 1,105 million |
| Net Profit | 91.7 million |
| Net Profit Margin | 8.3% |
| EBITDA | 168.4 million |
| H2 Net Sales Growth vs. H1 | +44% |
| DAX Measures | 90+ |
| Data Model | 14 tables: 7 fact + 7 dimension |
| Sales Transactions | 1,650 rows |
| Orders / Customers / Products | 1,181 / 420 / 40 |

*Monetary amounts are shown in millions, following the project presentation. All figures are based on simulated data.*

## Business Context & Objectives

The project is framed around four management questions:

1. **Where does revenue come from?** Identify the contribution of sales channels, regions, product categories, and customer groups; determine whether growth is driven by order volume or average order value.
2. **Where is profit being lost?** Investigate checkout abandonment, marketing efficiency, discounts, returns, cancellations, and product mix.
3. **Is the business financially and operationally sustainable?** Review cash flow, debt-service capacity, inventory availability, delivery performance, and supplier reliability.
4. **What should management do next?** Prioritize actions, estimate their potential impact, and define indicators to monitor.

The analysis follows a business storyline from **growth → profit leakage → sustainability → action**.

## Dashboard Structure

The Power BI report contains six pages:

| Page | Focus | Main KPIs and Analysis |
|---|---|---|
| **1. Overview** | Overall business performance | Net Sales, Gross Profit, Gross Margin, Orders, AOV, monthly sales trend, channel mix, and regional contribution |
| **2. Sales & Marketing** | Online sales and campaign effectiveness | Online Net Sales, Conversion Rate, Ad Spend, ROAS, Cost per Order, checkout funnel, campaign performance, and monthly advertising trends |
| **3. Customer** | Customer engagement and experience | Active Customers, Retention Rate, customer age profile, new-customer sales, ratings by delivery experience, and AOV by membership tier |
| **4. Product** | Product and category performance | Products Sold, Gross Sales, Lost Sales, Return/Cancel Rate, category sales and margin, Pareto analysis, and product-level performance |
| **5. Finance** | Profitability, liquidity, and debt-service capacity | Net Income, Net Margin, EBITDA, Current Ratio, DSCR, ROA, ROE, Asset Turnover, Inventory Turnover, and cash-flow movements |
| **6. Operations** | Inventory, fulfillment, and supplier performance | Fill Rate, Stockout Rate, OTIF, Days of Supply, Non-moving Stock, shortage reasons, supplier risk, inventory movement, and ABC classification |

## Key Findings

### 1. Revenue growth was volume-led

- Net Sales increased from **453 million in H1 to 652 million in H2**, a **44% increase**.
- Order volume increased by **46%**, while average order value was nearly flat, declining by **1.4%**.
- Store, Website, Marketplace, and Social Commerce contributed approximately **33%, 29%, 25%, and 14%** of sales, respectively.
- The South region accounted for **54.9%** of sales, indicating geographic concentration.

**Business implication:** Sustain order growth while reducing reliance on a single region. Monitor order volume and AOV separately rather than interpreting revenue growth alone.

### 2. Checkout abandonment and paid-media allocation create opportunities

- Of **1,107 checkout sessions**, **792** resulted in orders; **315** did not complete, equivalent to a **28.5% checkout drop-off**.
- Overall conversion rate was **2.92%** and total advertising spend was **96 million**, approximately **13% of online Net Sales**.
- Overall ROAS was **7.7x**.
- Social Ads and Search Ads consumed **48.9% of advertising spend** but generated only **25.6% of orders**.
- Email CRM recorded an estimated **23.6x ROAS**.

**Business implication:** Test checkout improvements before increasing acquisition spend, and evaluate campaign budgets using both spend share and order contribution.

### 3. Repeat customers are important, while late delivery weakens experience

- **318 of 388 active customers** had placed at least two orders, representing an **82% repeat-customer rate** among active customers.
- Customers acquired during the year contributed **19.5% of sales**; customers aged **25–34** contributed **44.6% of sales**.
- Average rating was **3.52** for late deliveries versus **4.08** for on-time deliveries.
- The late-delivery rate was **16.05%**.
- AOV differed by only around **21 thousand** between membership tiers.

**Business implication:** Prioritize retention and delivery reliability. Revisit membership benefits because the current tiers show limited AOV differentiation.

### 4. Fashion drives sales, while Beauty offers higher gross margin

- Fashion generated **404 million**, approximately **37% of Net Sales**, and contributed **53% of the company's sales growth**; its H2 sales increased by **71%**.
- Beauty had the highest gross margin at approximately **63%**, but contributed only **13% of sales**.
- Electronics Accessories had the lowest category gross margin at approximately **40%**.
- **27 of 40 products** generated **80% of Net Sales**.
- Sales lost through returns and cancellations were estimated at **73 million**.

**Business implication:** Protect the availability of key Fashion products while assessing opportunities to grow higher-margin categories and reduce return/cancellation losses.

### 5. Profitability is positive, but debt-service capacity is uneven

- Net Profit was **91.7 million**, with an **8.3% Net Profit Margin**; EBITDA was **168.4 million**.
- Estimated monthly break-even revenue was **66 million**.
- DSCR was below **1.0** in January, February, April, and June, with a cumulative debt-service shortfall of **23.2 million** across those months.
- A **10% revenue decline** was estimated to reduce annual DSCR to approximately **0.99**.
- Operating cash flow was negative in March, May, July, and November; the lowest month-end cash balance was **113.5 million** in September.

**Business implication:** Align principal repayments with stronger revenue months and maintain a liquidity buffer for weaker periods.

### 6. Inventory planning is the main recorded source of shortages

- Fill Rate was **95.85%**; Stockout Rate was **6.32%** of product–warehouse pairs.
- Approximately **89% of shortage quantity** was attributed to under-ordering or low forecasting, compared with around **10%** attributed to late supplier delivery.
- Supplier OTIF was **83.81%**.
- **5 of 9 suppliers** had OTIF below 85%, representing **59% of purchasing spend**.
- The two Fashion suppliers recorded OTIF of **67%** and **80%**.

**Business implication:** Improve demand forecasting and safety-stock planning first, while qualifying an additional Fashion supplier to reduce concentration risk.

## Recommendations

| Priority | Recommended Action | Scenario / Expected Direction |
|---|---|---|
| **1. Improve checkout completion** | Raise checkout completion from **71.5% to 80%**. | Estimated **94 additional orders** and approximately **32 million in additional profit**, without increasing advertising spend. |
| **2. Strengthen cash and debt planning** | Shift principal repayments toward stronger months (August–December) and arrange a liquidity facility. | A proposed buffer of approximately **25 million** would cover the modeled **23.2 million** cumulative shortfall in the four weaker months. |
| **3. Protect Fashion supply** | Add a third Fashion supplier; improve forecasting and safety stock for priority (A-class) inventory. | Target Fill Rate: **98%**. |
| **4. Scale efficient marketing** | Expand Email CRM and monitor paid-media efficiency. | Doubling Email CRM was estimated to add approximately **10 million in revenue**. Review Social Ads only if ROAS remains below **2.5x for two consecutive months**. |

**Interpretation note:** The presentation's executive summary describes approximately **42 million of potential additional profit** from checkout and Email CRM initiatives. The detailed recommendation slides break this into approximately **32 million additional profit** from checkout improvements and approximately **10 million additional revenue** from Email CRM. The Email CRM figure is stated as revenue in the detailed analysis and should not be treated as profit without further validation.

## Data Model & Analytical Approach

### Dataset scope

- **12 months** of simulated FY2025 data.
- **1,650 sales transaction rows**, **1,181 orders**, **420 customers**, and **40 products**.
- A **14-table star schema** consisting of **7 fact tables and 7 dimension tables**.
- Separate sales and funnel data sources have different levels of granularity; their relationship keys were handled during modeling.

### Workflow

1. **Data preparation and modeling** — organize the source data and build the 14-table star schema, taking differences in data granularity into account.
2. **KPI development with DAX** — create 90+ measures covering sales, marketing, customer, product, financial, and supply-chain performance.
3. **Data validation** — reconcile **80 out of 80 checked metrics** against the underlying data and cross-check order counts between sources.
4. **Dashboard design and insight development** — organize the report into six pages that move from business growth to profit leakage, sustainability, and management actions.

### KPI examples

- **Sales:** Net Sales, Gross Profit, Gross Margin, Orders, AOV, channel and regional contribution.
- **Marketing:** Conversion Rate, Ad Spend, ROAS, Cost per Order, checkout completion.
- **Customer:** Active Customers, Retention Rate, customer mix, ratings, membership-tier AOV.
- **Product:** Gross Sales, Lost Sales, Return Rate, Cancellation Rate, category margin, Pareto contribution.
- **Finance:** Net Income, Net Margin, EBITDA, Current Ratio, DSCR, ROA, ROE, Asset Turnover, Inventory Turnover, cash flow.
- **Operations:** Fill Rate, Stockout Rate, OTIF, Days of Supply, Non-moving Stock, supplier risk, ABC inventory classification.

## Tools & Skills Demonstrated

- **Power BI Desktop** — report design, interactive dashboards, and visual analysis.
- **DAX** — business KPI calculations and measures across six analytical domains.
- **Star-schema data modeling** — 14-table model with fact and dimension tables.
- **Data validation and reconciliation** — metric-level checks and cross-source order-count checks.
- **Business analysis** — translating observations into findings, quantified scenarios, and prioritized recommendations.

## Assumptions & Limitations

- All data is **simulated** for portfolio demonstration and does not describe a real company.
- The analysis covers only **one year (FY2025)**, so it cannot reliably separate seasonality from sustained growth. Next-year scenarios are directional estimates based on the same year's data and have not been back-tested.
- Financial calculations use project assumptions, including **20% tax**, delivery cost of **3.5% of revenue**, short-term borrowing interest of **11% per year**, and long-term borrowing interest of **9.5% per year**.
- Some findings describe associations rather than proven causal relationships. Real business data and controlled experiments would be needed to validate causal impact.
- The shortage-reason analysis is based on a small modeled shortage sample (**93 units**), so related conclusions should be interpreted cautiously.
- The incremental impacts in the recommendation section are scenario estimates, not guaranteed outcomes.

## Preview Dashboard

![Overview](Pictures/Overview.png)
![Sales](Pictures/Sales.png)
![Customer](Pictures/Customer.png)
![Product](Pictures/Product.png)
![Finance](Pictures/Finance.png)
![Operation](Pictures/Operation.png)

---

*Business Performance Report | Retail Sales & Operations Analysis | FY2025*  
*Personal Data Analyst Portfolio Project — Simulated Data*
