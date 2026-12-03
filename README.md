# Foodpanda Business Performance Analysis

An interactive Power BI portfolio project analyzing food delivery business performance across revenue, restaurants, customers, delivery operations, riders, discounts, and financial metrics.

## Project overview

This Power BI report is organized into five analytical pages:

1. **Overview** — revenue, profit margin, average order value, order volume, unique customers, revenue trend, country performance, order status, and payment methods.
2. **Restaurant Performance** — restaurant count, brand and cuisine coverage, top restaurants, category performance, revenue versus rating, and cuisine performance.
3. **Delivery & Rider Performance** — rider and delivery KPIs, on-time and late delivery performance, city comparisons, and top rider/order analysis.
4. **Financial Analytics** — gross revenue, gross profit, total cost, Foodpanda net revenue, discounts, profit margin, monthly revenue versus cost, profit trend, and category revenue.
5. **Financial Insights** — restaurant commission, discount rate, average profit and discount per order, category highlights, discount trends, and discount-versus-profit analysis.

## 📊 Dashboard Pages

### 1. Overview
KPIs: total revenue, profit margin, average order value, total orders, unique customers. Monthly revenue trend, revenue by category, country and payment method, and order fulfilment status.

![Overview](images/01-overview.png)
<img width="626" height="350" alt="Financial Insights" src="https://github.com/user-attachments/assets/78eb8caf-501c-47cc-97ca-79a043433e6c" />

### 2. Restaurant
170 restaurants, 40 brands, 16 cuisines. Top 10 restaurants by revenue, category and cuisine performance, revenue versus rating.

![Restaurant](images/02-restaurant.png)

### 3. Delivery & Rider
On-time delivery against a 75% target, delivery time trend, top riders by orders delivered, top delivery cities and rider ratings.

![Delivery & Rider](images/03-delivery-rider.png)

### 4. Financial Analytics
Gross revenue, gross profit, total cost, net revenue and discounts. Monthly revenue versus cost, cost trend, gross profit trend and revenue by category.

![Financial Analytics](images/04-financial-analytics.png)

### 5. Financial Insights
Commission, discount rate, average profit and discount per order. Profit and discount by category, and monthly discount rate trend.

![Financial Insights](images/05-financial-insights.png)

<img width="626" height="350" alt="Financial Insights" src="https://github.com/user-attachments/assets/78eb8caf-501c-47cc-97ca-79a043433e6c" />
<img width="624" height="351" alt="Financial Analytics" src="https://github.com/user-attachments/assets/beda61f1-96f5-4903-ba26-40b1d6d10d21" />
<img width="627" height="351" alt="Delivery and Rider" src="https://github.com/user-attachments/assets/75705c78-8a74-494a-b124-276583bb4bae" />
<img width="626" height="349" alt="Restaurant" src="https://github.com/user-attachments/assets/5b62790c-b956-485c-acfd-3760c19d1675" />
<img width="626" height="352" alt="Overview" src="https://github.com/user-attachments/assets/6a5271c1-04ea-4748-94dc-908f600e6ebb" />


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


