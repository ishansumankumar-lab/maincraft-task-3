# Global Superstore — Business Insights & Recommendations

Analysis of the Global Superstore transactional dataset (2011–2014), built as a formula-driven Excel KPI model paired with an interactive Power BI dashboard.

**Prepared by:** Suman | PGDM (Business Analytics & Finance), Lloyd Business School
**Source files:** `Global_Superstore_Analysis.xlsx` · `main_craft_task_3.pbix`

---

## 1. Project Overview

This project analyzes order-level sales data from Global Superstore to identify where the business is generating revenue and profit efficiently, and where value is being lost. The underlying workbook is a formula-driven KPI and business-analysis model in Excel (SUMIFS / AVERAGEIFS / COUNTIFS against a cleaned data table, a pivot-style cross-tab, and a one-page navigation dashboard), paired with a Power BI report (`main_craft_task_3.pbix`) for interactive exploration. The goal is to translate raw KPIs into decision-ready insights and recommendations for category, discount, shipping, and regional strategy.

## 2. Dataset

| Field | Detail |
|---|---|
| Source | `Global_Superstore.csv` (order-line level) |
| Order-line rows | 51,290 |
| Unique orders | 25,035 |
| Unique customers | 4,873 |
| Time span | 2011 – 2014 (4 years) |
| Categories / Sub-categories | 3 Categories · 17 Sub-Categories |
| Regions | 13 (incl. Africa, Central, EMEA, North Asia, Southeast Asia, etc.) |
| Key fields | Sales, Profit, Discount, Quantity, Shipping Cost, Ship Mode, Category, Sub-Category, Customer, Region |

**Data-quality note:** the raw Order Date and Ship Date fields in the source file are corrupted (all rows contain a placeholder timestamp instead of a real date). Valid Year (2011–2014) and ISO week-number fields were used to construct Est_Month / Est_Quarter proxies so seasonal trends could still be analyzed. Monthly and quarterly figures should be read as directional trends, not exact calendar-date figures.

## 3. Business Problem

Global Superstore's leadership needs visibility into which categories, regions, discount levels, and shipping modes are actually driving profit — versus which ones are driving revenue without profit, or actively destroying value. Without this view, discounting decisions, regional investment, and inventory planning are made without a clear read on profitability, which risks scaling the wrong parts of the business.

## 4. Key Performance Indicators (KPIs)

| Revenue | Profit | Profit Margin | Order-Level AOV | Customers |
|---|---|---|---|---|
| $12.64M | $1.47M | 11.61% | $505.01 | 4,873 |

**KPI Breakdown by Category**

| Category | Revenue | Profit | Profit Margin | Avg. Discount |
|---|---|---|---|---|
| Furniture | $4,110,884 | $285,205 | 6.94% | 16.81% |
| Office Supplies | $3,787,330 | $518,474 | 13.69% | 13.74% |
| Technology | $4,744,691 | $663,779 | 13.99% | 13.53% |

**KPI Breakdown — Notable Regions**

| Region | Revenue | Profit Margin | Orders |
|---|---|---|---|
| Central (highest revenue) | $2,822,399 | 11.03% | 11,117 |
| Canada (lowest revenue, highest margin) | $66,932 | 26.62% | 384 |
| Southeast Asia (lowest margin) | $884,438 | 2.02% | 3,129 |
| EMEA | $806,184 | 5.45% | 5,029 |

## 5. Tools Used

- **Microsoft Excel** — data cleaning & validation, live formula-driven KPI dashboard (SUMIFS / AVERAGEIFS / COUNTIFS), pivot-style cross-tabs with a slicer-style dropdown filter and heatmap conditional formatting, one-page navigation dashboard.
- **Power BI** (`main_craft_task_3.pbix`) — interactive report layer with custom visuals (Sankey, Double Donut) for drill-down exploration of category, region, and discount performance.
- **Python** (pandas / matplotlib) — used to produce the summary visuals below.

## 6. Dashboard Images

The charts below summarize the four cuts of the data that most directly explain the insights and recommendations in this project: category profitability, the discount-to-profit relationship, seasonality, and regional revenue spread.

![Revenue vs. Profit by Category](fig1_revenue_vs_profit_by_category.png)
*Fig 1. Technology leads on both revenue and profit; Furniture's profit lags well behind its revenue share.*

![Profit Margin Collapses as Discounting Increases](fig2_discount_vs_margin.png)
*Fig 2. Profit margin turns negative once discounts exceed ~20% — the 40%+ bands actively destroy profit.*

![Estimated Monthly Revenue Trend](fig3_monthly_revenue_trend.png)
*Fig 3. Revenue peaks around September and December (proxy months) — seasonal demand, not steady state.*

![Revenue by Region](fig4_revenue_by_region.png)
*Fig 4. Central, South and North are the revenue anchors; Canada is smallest by volume but most profitable per dollar sold.*

## 7. Business Insights

- **Technology is the profit engine of the business.** It generates $4.74M in revenue (37.5% of total) and $663,779 in profit — 45.2% of total company profit — the highest of any category, on a 13.99% margin.
- **Furniture generates high revenue but disproportionately low profitability.** It contributes 32.5% of total revenue ($4.11M) but only 19.4% of total profit ($285,205), because its average discount (16.81%) is the highest of the three categories and its margin (6.94%) is roughly half the company average of 11.61%.
- **Discounting above ~20% converts sales into losses.** Profit margin falls from 25.32% at 0% discount to 15.65% in the 0–20% band, then turns negative at 20–40% onward: -35.09% margin in the 40–60% band and -112.86% in the 60%+ band, where the company loses more than the value of the sale. The overall correlation between discount level and profit is -0.32.
- **Tables is the single worst-performing sub-category.** It is the only sub-category with a negative profit margin (-8.47%), losing $64,083 on $757,034 of revenue — concentrated inside Furniture and a major driver of that category's weak profitability.
- **Revenue is heavily concentrated in three regions.** Central, South and North together account for roughly $5.67M of the $12.64M total, while Canada is the smallest market by volume ($66,932) yet posts the highest regional margin at 26.62% — a strong margin-per-dollar market currently under-scaled.
- **Southeast Asia and EMEA are volume without profit.** Southeast Asia generates $884,438 in revenue at only a 2.02% margin, and EMEA generates $806,184 at 5.45% — both far below the 11.61% company average, signalling pricing, cost, or discount issues specific to those markets.
- **Five locations are actively unprofitable.** Istanbul (-$29,034), Lagos (-$25,923), Texas (-$25,729), Ohio (-$16,971) and Izmir (-$15,730) are the five biggest loss centers in the dataset and warrant a dedicated review.
- **Standard Class shipping is both the cheapest and the most profitable mode.** It handles 60% of all orders (30,775 of 51,290) at the lowest average shipping cost ($19.97) and the highest average profit margin (11.75%), while Same Day shipping costs more per order ($42.94) without a margin advantage (11.42%).
- **Revenue is seasonal, not steady.** Based on the estimated month proxy, revenue peaks around September ($1.62M) and December ($1.96M), roughly double the trough months of January–February (~$550K) — inventory and staffing should flex accordingly.
- **A small number of customers and repeat loss-orders concentrate risk and value.** The top 5 customers each contribute $35,000–$40,500 in individual revenue, while a separate group of customers (e.g. Darrin Van Huff, Maureen Gastineau) each have 33–40 loss-making order lines — a useful proxy for return/service issues in the absence of an explicit returns table.

## 8. Business Recommendations

1. **Increase inventory on proven top sellers.** Prioritize stock for the top 10 revenue products — dominated by smartphones (Apple, Cisco, Motorola, Nokia, Samsung), the Canon imageCLASS 2200 copier, and executive leather armchairs — given their consistent, high-value demand.
2. **Reduce discounts, especially in Furniture.** Cap standard discounting at 20%; margin turns negative beyond that point. Furniture's average 16.81% discount should be brought down toward the Technology/Office Supplies level (~13.5%), with Tables and Bookcases reviewed first.
3. **Optimize shipping mix.** Shift a greater share of eligible orders to Standard Class, which is both the cheapest ($19.97/order) and the highest-margin (11.75%) mode; reassess whether Same Day shipping's premium cost ($42.94/order) is justified given no margin uplift.
4. **Focus marketing budget on Technology and high-margin regions.** Technology returns the best profit-to-revenue ratio; Central, South and Canada are the strongest-performing regions by revenue and/or margin and should receive proportionally more marketing investment.
5. **Improve underperforming regions.** Southeast Asia (2.02% margin) and EMEA (5.45% margin) need a pricing/cost review; Istanbul, Lagos, Texas, Ohio and Izmir — the five biggest loss centers — should be investigated for discount, freight or product-mix issues.
6. **Upsell premium products.** Use the top-10 product list (premium phones, copiers, leather seating) as anchor SKUs for bundling and upsell paths, particularly in Technology and premium Furniture lines.
7. **Reduce returns / loss-making order lines.** Investigate the customers with the highest counts of loss-making order lines (e.g. 33–40 each) as a proxy for returns or service failures, and address root causes (product quality, fulfillment errors, or mis-priced discounts) rather than absorbing the loss repeatedly.
8. **Improve customer retention.** Build a dedicated account-management or loyalty approach for top-revenue customers ($35K–$40K+ each), since a small customer base contributes an outsized share of revenue.

## 9. Future Improvements

- Repair the source Order Date / Ship Date fields so trend analysis reflects real calendar dates rather than Year + estimated-month proxies.
- Add an explicit Returns/Refund table rather than relying on negative-profit order lines as a proxy.
- Connect the cleaned Excel data model directly to the Power BI report (`main_craft_task_3.pbix`) for a single source of truth and automated refresh, rather than maintaining parallel Excel and Power BI views.
- Introduce native Excel PivotTables/Slicers on the already-cleaned SuperstoreData table for self-service exploration by non-technical stakeholders.
- Extend the discount-vs-profit analysis to the sub-category and product level to set SKU-specific discount ceilings rather than a single company-wide threshold.
- Layer in cost-of-goods and customer-acquisition-cost data, currently not in this dataset, to move from gross profit margin to a fuller unit-economics view.

---

*Generated from `Global_Superstore_Analysis.xlsx` and `main_craft_task_3.pbix`.*
