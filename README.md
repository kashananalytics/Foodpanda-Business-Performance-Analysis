# Foodpanda Business Performance Analysis

An interactive Power BI portfolio project analyzing food delivery business performance across revenue, restaurants, customers, delivery operations, riders, discounts, and financial metrics.

## Project overview

This Power BI report is organized into five analytical pages:

1. **Overview** — revenue, profit margin, average order value, order volume, unique customers, revenue trend, country performance, order status, and payment methods.
2. **Restaurant Performance** — restaurant count, brand and cuisine coverage, top restaurants, category performance, revenue versus rating, and cuisine performance.
3. **Delivery & Rider Performance** — rider and delivery KPIs, on-time and late delivery performance, city comparisons, and top rider/order analysis.
4. **Financial Analytics** — gross revenue, gross profit, total cost, Foodpanda net revenue, discounts, profit margin, monthly revenue versus cost, profit trend, and category revenue.
5. **Financial Insights** — restaurant commission, discount rate, average profit and discount per order, category highlights, discount trends, and discount-versus-profit analysis.

## Key dashboard metrics

Values below are taken from the supplied dashboard snapshot and may change when slicers or filters are applied.

| Metric | Dashboard value |
|---|---:|
| Gross revenue | $79.06K |
| Gross profit | $42.43K |
| Gross profit margin | 53.7% |
| Total orders | 3,620 |
| Average order value | $20.74 |
| Unique customers | 794 |
| Restaurants | 170 |
| Restaurant brands | 40 |
| Restaurant cuisines | 16 |
| Riders | 181 |
| Average rider rating | 3.74 |
| Average delivery time | 41 |
| On-time delivery | 35.86% |
| Late delivery | 64.14% |
| Foodpanda net revenue | $11.24K |
| Restaurant commission | $11.94K |
| Total discounts | $3.96K |
| Discount rate | 5.0% |

## Business insights from the dashboard

- **Delivery reliability is the clearest operational issue:** late deliveries account for 64.14% while on-time delivery is 35.86%. This suggests a need to investigate city-level delivery patterns, rider capacity, restaurant preparation delays, and peak-hour demand.
- **Customer base and order volume:** 3,620 orders from 794 unique customers equates to approximately 4.56 orders per customer across the dataset period. This is a simple overall average, not a cohort-based retention measure.
- **Profitability:** gross profit of $42.43K against gross revenue of $79.06K gives a displayed gross profit margin of about 53.7%. The margin should be interpreted using the project's specific gross profit and revenue definitions.
- **Discount exposure:** total discounts are approximately $3.96K, with a displayed discount rate of 5.0%. Fast Food is shown as the leading category for both gross profit and discounts; this does not by itself prove discounts caused higher profit.
- **Restaurant network:** the report covers 170 restaurants, 40 brands, and 16 cuisines. Average restaurant rating is shown as 4.01.
- **Rider operations:** 181 riders are represented, with an average rider rating of 3.74. Rider-level order comparisons can help identify workload concentration, but should be considered alongside delivery time and customer outcomes.

## Important interpretation / QA note

On the Financial Insights page, the card currently labelled **“Net Profit per Order”** displays **$3.11**. In the DAX design discussed during development, this calculation is Foodpanda Net Revenue divided by distinct orders. If that is still the formula, rename the card to **“Foodpanda Net Revenue per Order”**. It should not be called net profit unless operating expenses and all relevant costs have been deducted to calculate actual net profit.

Also verify that the definition of “Average Delivery Time” excludes cancelled/refunded orders where appropriate, and document the unit (minutes) in the visual title or tooltip.

## Tools and techniques

- Microsoft Power BI
- Power Query for data preparation (where used)
- DAX measures and calculated calendar table
- KPI cards, slicers, bar/column charts, line charts, combo charts, and scatter analysis
- Time-based and category-based performance analysis

## Repository structure

```text
foodpanda-business-performance-analysis/
├── README.md
├── dashboard/
│   └── Food_Panda_Business_Performance_Analysis.pbix
└── docs/
    ├── business-insights.md
    ├── dashboard-page-1.png
    ├── dashboard-page-2.png
    └── dashboard-page-3.png
```

## How to use

1. Download or clone this repository.
2. Open `dashboard/Food_Panda_Business_Performance_Analysis.pbix` in Microsoft Power BI Desktop.
3. Use the page navigation and slicers to explore the report.
4. Review `docs/business-insights.md` for the main findings and interpretation notes.

## Data and privacy

The PBIX contains the report/model packaged for Power BI. The raw CSV is not included in this repository package because a separately shareable source-data file was not provided with this final upload. Before making the repository public, confirm that the source data is permitted for public sharing and contains no personal or confidential information.

## Author

**Kashan Ahmed**  
Data Analyst | Power BI | Excel | SQL (Beginner)

- GitHub: `kashananalytics`

## Disclaimer

This is an independent portfolio analysis project. The findings reflect the data and metric definitions included in the supplied Power BI report and should not be treated as official Foodpanda company reporting.

# Business Insights & Recommendations

## 1. Delivery performance requires attention
The dashboard reports 35.86% on-time delivery and 64.14% late delivery. Late delivery is therefore the most prominent operational issue in the current snapshot.

**Recommended action:** prioritize the cities with the highest late-delivery rates, then investigate whether delays are associated with rider availability, restaurant preparation time, distance, or order peaks. Track on-time delivery weekly after interventions.

## 2. Customer activity
The report shows 3,620 orders and 794 unique customers. This is approximately 4.56 orders per customer over the full reporting period.

**Recommended action:** segment customers into first-time and repeat customers, then analyze repeat purchase frequency and revenue contribution. A customer cohort view would make retention conclusions stronger.

## 3. Profitability and revenue
Gross revenue is $79.06K, gross profit is $42.43K, and gross profit margin is 53.7%.

**Recommended action:** compare gross profit margin by restaurant category, city, and month. Investigate categories or periods with high revenue but weaker margins before increasing promotional spend.

## 4. Discounts
The dashboard shows $3.96K in discounts and a 5.0% discount rate. Fast Food is highlighted as the category with the highest discount total and the highest gross profit.

**Recommended action:** measure incremental orders and contribution margin for discounted versus non-discounted orders. High discount totals alone do not establish that promotions are effective.

## 5. Restaurant and rider network
The dashboard reports 170 restaurants, 40 brands, 16 cuisines, and 181 riders. Average restaurant rating is 4.01 and average rider rating is 3.74.

**Recommended action:** review low-rated restaurants and riders alongside order volume, delivery time, and complaint/refund outcomes. Avoid ranking performance on ratings alone.

## Metric caveats
- The $3.11 card labelled “Net Profit per Order” should be relabelled “Foodpanda Net Revenue per Order” if it is calculated as Foodpanda Net Revenue divided by order count.
- Add “minutes” to the average delivery-time metric if the underlying field is measured in minutes.
- Confirm whether delivery-time calculations exclude cancelled and refunded orders.
- Treat all displayed figures as filter-dependent dashboard snapshot values.
