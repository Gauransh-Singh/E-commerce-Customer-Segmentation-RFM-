# 🛒 E-Commerce Customer Segmentation (RFM)

> **RFM-based customer segmentation across 19,870+ customers using Power BI & DAX**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-06D6A0?style=for-the-badge)

---

## 📌 Project Overview

This project builds an end-to-end **RFM (Recency, Frequency, Monetary)** customer segmentation system for a synthetic e-commerce dataset. The goal is to identify distinct customer groups based on purchasing behavior and surface actionable business insights through an interactive 3-page Power BI dashboard.

**Business Problem:** Not all customers are equal. A business needs to know who its best customers are, who is at risk of churning, and where advertising spend is delivering real returns.

---

## 📊 Dashboard Pages

### Page 1 — RFM Customer Segmentation
Executive overview with KPIs, revenue trends, and top performers.

| KPI | Value |
|-----|-------|
| Total Customers | 19.87K |
| Total Revenue | $55.31M |
| Total Transactions | 100K |
| Avg Order Value | $553 |
| Active Customers | 11.85K |

**Visuals:** Treemap (Revenue by Category & Region), Dual-line chart (Revenue & Active Customers over time), Top 5 by Category / Region / Customer

---

### Page 2 — Customer Intelligence
Deep dive into customer behavior and RFM segmentation.

| KPI | Value |
|-----|-------|
| Avg Recency | 182 days |
| Avg Frequency | 5.03 orders |
| Avg Monetary | $2.78K |
| Champion % | 8.48% |
| At Risk Count | 1,977 |

**Visuals:** Donut chart (segment distribution), RFM table with conditional formatting, Scatter plots (Recency × Frequency, Recency × Monetary)

---

### Page 3 — Marketing & Product Performance
Advertising effectiveness and product category analysis.

| KPI | Value |
|-----|-------|
| Total Ad Spend | $11M |
| ROAS | 5.01 |
| Avg CTR | 0.10 |
| Avg CPC | $1.05 |
| Avg Conversion Rate | 0.20 |

**Visuals:** Ad Spend by Category, ROAS by Category, Clicks by Category, Ad Spend vs Revenue scatter, Units Sold, Avg Conversion Rate

---

## 🧠 RFM Methodology

RFM segments customers on three behavioral dimensions:

| Dimension | Measure | Logic |
|-----------|---------|-------|
| **Recency (R)** | Days since last purchase | Lower = better (recent buyer = warm lead) |
| **Frequency (F)** | Number of distinct orders | Higher = better (loyal buyer) |
| **Monetary (M)** | Total revenue generated | Higher = better (high value customer) |

### Reference Date Design Decision
Since the dataset is historical (2024), `TODAY()` would make all customers appear equally old. Instead, the **maximum transaction date in the dataset** is used as the reference point — industry-standard practice for static RFM datasets.

```dax
Reference Date = MAX(synthetic_ecommerce_data[Transaction_Date])
```

---

## 🏷️ Customer Segments

| Segment | % of Customers | Profile | Recommended Action |
|---------|---------------|---------|-------------------|
| 🏆 Champion | 8.48% | High R, F & M | Reward & retain |
| 💜 Loyal | 37.82% | High F & M, good recency | Upsell & cross-sell |
| 🌱 Promising | 9.95% | Recent buyers, growing value | Nurture & engage |
| ⚠️ Needs Attention | 4.2% | Average across dimensions | Re-engage campaigns |
| 🔥 At Risk | 3.51% | High F & M but inactive recently | Win-back offers |
| ❌ Lost | 36.04% | Low recency, low engagement | Low-cost reactivation |

---

## 💡 Key Business Insights

1. **Revenue Concentration** — Champions (8.48% of customers) drive disproportionate revenue, consistent with the Pareto principle. Retention of this group is critical.

2. **At-Risk Revenue Opportunity** — 1,977 At Risk customers were once high-value but have gone inactive. Targeted win-back campaigns could recover significant revenue.

3. **Advertising Efficiency** — Overall ROAS of 5.01 is healthy. The Books category delivers the highest ROAS despite moderate spend — indicating an underinvestment opportunity.

4. **Geographic Performance** — Asia leads in total revenue across all categories. Regional campaigns for Europe and North America could help balance growth.

---

## 🔧 DAX Highlights

### Core RFM Measures
```dax
Recency = 
CALCULATE(
    DATEDIFF(
        MAX(synthetic_ecommerce_data[Transaction_Date]),
        [Reference Date],
        DAY
    )
)

Frequency = DISTINCTCOUNT(synthetic_ecommerce_data[Transaction_ID])

Monetary = SUM(synthetic_ecommerce_data[Revenue])
```

### Rank Measures
```dax
RecencyRank = 
RANKX(ALL(synthetic_ecommerce_data[Customer_ID]), [Recency],, ASC, Dense)

FrequencyRank = 
RANKX(ALL(synthetic_ecommerce_data[Customer_ID]), [Frequency],, DESC, Dense)

MonetaryRank = 
RANKX(ALL(synthetic_ecommerce_data[Customer_ID]), [Monetary],, DESC, Dense)
```

### Segmentation Logic
Ranks are normalized to a 1–5 scale using percentile buckets, then combined into named segments. Recency is weighted as the primary dimension following standard RFM methodology.

---

## 🗂️ Repository Structure

```
E-commerce Customer Segmentation (RFM)/
│
├── powerbi dashboard/     # .pbix Power BI file
├── data/                  # Source dataset
├── Dashboard pdf/         # Exported dashboard PDF
└── README.md
```

---

## 🛠️ Tools Used

- **Power BI Desktop** — Dashboard development & data modeling
- **DAX** — RFM scoring, ranking, segmentation logic, KPI measures
- **Power Query** — Data import and transformation
- **Kaggle** — Synthetic e-commerce dataset source

---

## 👤 Author

**Gauransh Singh**    
📂 [Portfolio](https://gauransh-singh.vercel.app) | 💼 [LinkedIn](https://linkedin.com/in/gauransh-singh-211586294)
