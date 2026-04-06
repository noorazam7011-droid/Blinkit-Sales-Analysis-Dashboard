<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/2/20/Blinkit-yellow-app-icon.svg" width="90" height="90" alt="Blinkit Logo"/>

# 🛒 BlinkIT Grocery Sales Analysis Dashboard

### *Turning Grocery Data into Actionable Retail Intelligence*

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/en-us/microsoft-365/excel)
[![Data Analysis](https://img.shields.io/badge/Data%20Analysis-0078D4?style=for-the-badge&logo=databricks&logoColor=white)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)]()

*An end-to-end sales analytics project built on BlinkIT's grocery retail data — exploring outlet performance, product trends, and customer behaviour across India's quick-commerce landscape.*

</div>

---

## 📌 Table of Contents

- [📖 Project Overview](#-project-overview)
- [🖥️ Dashboard Walkthrough](#️-dashboard-walkthrough)
- [📊 KPI Deep Dive](#-kpi-deep-dive)
- [🔍 Visual Analysis Breakdown](#-visual-analysis-breakdown)
- [📈 Key Insights & Findings](#-key-insights--findings)
- [🗃️ Dataset Description](#️-dataset-description)
- [🔧 Tools & Technologies](#-tools--technologies)
- [📂 Project Structure](#-project-structure)
- [🚀 How to Use](#-how-to-use)
- [💡 Business Recommendations](#-business-recommendations)
- [🙋 About the Analyst](#-about-the-analyst)

---

## 📖 Project Overview

> **BlinkIT** (formerly Grofers) is India's last-minute grocery delivery app promising delivery in under 10 minutes. This project dives deep into BlinkIT's sales data to uncover patterns across **10 outlets**, **16 product categories**, and **8,523 transactions** — helping drive smarter, data-backed business decisions.

This analysis was conducted as part of a data analytics portfolio project — simulating a real-world retail analytics workflow from raw data ingestion to an interactive Power BI dashboard.

---

## 🖥️ Dashboard Walkthrough

### 🏠 Home Page

> The dashboard opens with a clean, branded **Home Screen**. Users can navigate to the full analytics view by clicking the **DASHBOARD** button, or via the keyboard shortcut described on screen.

<div align="center">
<img src="home_page.png" alt="BlinkIT Dashboard Home Page" width="85%"/>

*↑ Home Page — Entry point of the BlinkIT Sales Analysis Dashboard*
</div>

---

### 📊 Full Dashboard View

> Clicking **DASHBOARD** reveals the complete analytics interface — a rich, multi-panel layout with KPI cards, interactive filters, charts, and a detailed outlet breakdown table.

<div align="center">
<img src="dashboard_full.png" alt="BlinkIT Full Dashboard" width="100%"/>

*↑ Full Dashboard — All key metrics, charts, and filters in one unified view*
</div>

---

## 📊 KPI Deep Dive

The top section of the dashboard features **4 headline KPI cards**, each showing a critical business metric at a glance. These cards dynamically update based on the active filter selections.

---

### 💰 KPI 1 — Total Sales

<div align="center">
<img src="kpi_total_sales.png" alt="Total Sales KPI" width="32%"/>
</div>

| Attribute | Detail |
|---|---|
| **Value** | **$1.20M** |
| **What it measures** | Total cumulative revenue across all outlets and product categories |
| **Why it matters** | The single most important business health metric — sets the baseline for all percentage-based comparisons and trend analysis |

---

### 📦 KPI 2 — Average Sales per Item

<div align="center">
<img src="kpi_avg_sales.png" alt="Avg Sales KPI" width="32%"/>
</div>

| Attribute | Detail |
|---|---|
| **Value** | **141** |
| **What it measures** | Mean revenue generated per individual item transaction |
| **Why it matters** | Indicates pricing efficiency. The consistent ~141 avg across all outlet types signals a well-calibrated, uniform pricing structure network-wide |

---

### 🛍️ KPI 3 — Number of Items

<div align="center">
<img src="kpi_no_items.png" alt="No of Items KPI" width="32%"/>
</div>

| Attribute | Detail |
|---|---|
| **Value** | **8,523** |
| **What it measures** | Total number of product-outlet records (transactions) in the dataset |
| **Why it matters** | Reflects assortment breadth. Cross-referenced with revenue, it highlights high-volume but low-revenue categories — prime candidates for margin improvement |

---

### ⭐ KPI 4 — Average Rating

<div align="center">
<img src="kpi_avg_rating.png" alt="Avg Rating KPI" width="32%"/>
</div>

| Attribute | Detail |
|---|---|
| **Value** | **3.9 / 5** |
| **What it measures** | Average customer satisfaction score across all outlets and items |
| **Why it matters** | Ratings directly correlate with repeat purchase rates. A 3.9 indicates positive but improvable sentiment — closing the gap to 4.5+ would meaningfully impact customer retention |

---

## 🔍 Visual Analysis Breakdown

### 🎛️ Filter Panel

<div align="center">
<img src="filter_panel.png" alt="Filter Panel" width="26%"/>
</div>

The central **Filter Panel** enables dynamic slicing of every visual on the dashboard simultaneously:

| Filter | Options |
|---|---|
| **Outlet Type** | Supermarket Type 1 / 2 / 3, Grocery Store |
| **Outlet Size** | Small, Medium, High |
| **Item Type** | All 16 product categories |
| **Avg Sales Gauge** | Real-time needle gauge (range: 0 – 281) |

Navigation buttons — **Home 🏠**, **Reset 🔄**, and **Info / Q&A ℹ️** — are also housed here for easy access.

---

### 📉 Left Panel — Fat Content & Item Analysis

<div align="center">
<img src="left_panel.png" alt="Left Panel - Fat Content and Item Type" width="80%"/>
</div>

This panel contains four interactive components:

**① Metric Toggle Tabs** — Switches ALL charts between `Total Sales` · `Avg Sales` · `No of Items` · `Avg Rating` with a single click.

**② Fat Content Donut Chart** — Confirms strong consumer preference for healthier options:
- 🟢 **Low Fat — 6K items** (majority)
- 🟡 **Regular — 3K items**

**③ Item Type Bar Chart — Top Categories by Volume:**

| Rank | Category | Items |
|---|---|---|
| 1 | Fruits & Vegetables | 1,232 |
| 2 | Snack Foods | 1,200 |
| 3 | Household | 910 |
| 4 | Frozen Foods | 856 |
| 5 | Dairy | 682 |
| 6 | Canned | 649 |
| 7 | Baking Goods | 648 |
| 8 | Health & Hygiene | 520 |

**④ Fat by Outlet (Tier Breakdown)** — Stacked bar chart showing Low Fat vs Regular split across Tier 1, 2, and 3 cities. Tier 3 leads in both categories, reinforcing the semi-urban market opportunity.

---

### 📈 Right Panel — Outlet Establishment, Location & Type

<div align="center">
<img src="right_panel.png" alt="Right Panel - Outlet Establishment and Type" width="88%"/>
</div>

**① Outlet Establishment Trend (Line + Area Chart)**
Tracks sales by the year each outlet was established (2011–2022). A clear **sales peak is visible around 2018**, followed by a decline — outlets established in that year have had optimal time to mature, accumulate loyal customers, and maximise revenue.

**② Outlet Location — City Tier Breakdown:**

```
Tier 3  ████████████████████████████  3K  ← Highest
Tier 2  ████████████████████████████  3K
Tier 1  ████████████████████          2K  (71.3%)
```

> Tier 3 cities match or outperform Tier 1 metros — a significant finding that challenges the conventional "urban-first" expansion mindset.

**③ Outlet Type Performance Table:**

| Outlet Type | Total Sales | Avg Sales | No. of Items | Avg Rating | Item Visibility |
|---|---|---|---|---|---|
| Supermarket Type 01 | **$0.79M** | 141.21 | **5,577** | 3.92 | 0.06 |
| Grocery Store | $0.15M | 140.29 | 1,083 | **3.93** | **0.10** |
| Supermarket Type 02 | $0.13M | **141.68** | 928 | **3.93** | 0.06 |
| Supermarket Type 03 | $0.13M | 139.80 | 935 | 3.91 | 0.06 |

> 💡 Despite Supermarket Type 1 dominating in volume (5,577 items), **all outlet types maintain a near-identical Avg Sales of ~141** — indicating disciplined, consistent pricing across the entire network.

---

## 📈 Key Insights & Findings

<div align="center">

### 🏆 Headline Numbers at a Glance

| Metric | Value |
|--------|-------|
| 💵 Total Sales Revenue | **$1.20 Million** |
| 📦 Total Items Analysed | **8,523** |
| ⭐ Avg Customer Rating | **3.9 / 5** |
| 🏪 Total Outlets | **10** |
| 📊 Avg Sales per Item | **$141** |

</div>

---

**🔑 Top 5 Strategic Insights:**

**1. 🏬 Supermarket Type 1 is the undisputed revenue engine**
$0.79M out of $1.20M total (65.8%) flows through this format. Its high item count (5,577) and broad assortment make it the primary driver of both volume and revenue.

**2. 🥗 Health-conscious purchasing is the new normal**
~64.6% of all items sold are Low Fat. This isn't a niche trend — it's the mainstream. Procurement and marketing strategies should reflect this reality.

**3. 🌆 Tier 3 cities are an underrated growth engine**
Semi-urban markets match Tier 1 metros in sales volume despite fewer resources and lower brand awareness — suggesting significantly higher organic demand per outlet.

**4. 📅 2018-established outlets are the top performers**
The establishment trend peaks sharply around 2018. These outlets have had 6–8 years to build customer loyalty, staff expertise, and supply chain efficiency.

**5. 🥦 Fresh produce & snacks carry the entire revenue basket**
Fruits & Vegetables and Snack Foods are simultaneously the highest volume AND highest revenue categories — they must be treated as non-negotiable priority categories for availability and freshness.

---

## 🗃️ Dataset Description

**File:** `BlinkIT_Grocery_Data.xlsx` &nbsp;|&nbsp; **Records:** 8,523 rows × 12 columns

| Column | Type | Description |
|--------|------|-------------|
| `Item Fat Content` | Categorical | Low Fat / Regular |
| `Item Identifier` | String | Unique product code |
| `Item Type` | Categorical | 16 product categories |
| `Outlet Establishment Year` | Integer | Year outlet opened (2011–2022) |
| `Outlet Identifier` | String | Unique outlet code |
| `Outlet Location Type` | Categorical | Tier 1 / Tier 2 / Tier 3 |
| `Outlet Size` | Categorical | Small / Medium / High |
| `Outlet Type` | Categorical | Grocery Store / Supermarket Type 1/2/3 |
| `Item Visibility` | Float | % shelf space allocated to item |
| `Item Weight` | Float | Product weight in kg |
| `Sales` | Float | Item-level sales revenue |
| `Rating` | Float | Customer rating (1–5) |

---

## 🔧 Tools & Technologies

<div align="center">

| Tool | Purpose |
|------|---------|
| ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black) | Interactive Dashboard & Visualisations |
| ![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white) | Data Source & Initial Exploration |
| ![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat&logo=microsoft&logoColor=white) | Custom Measures & KPI Calculations |
| ![Power Query](https://img.shields.io/badge/Power%20Query-742774?style=flat&logo=microsoft&logoColor=white) | Data Cleaning & Transformation |

</div>

---

## 📂 Project Structure

```
📁 blinkit-sales-analysis/
│
├── 📊 Blinkit_Sales_Analysis_Dashboard.pbix   ← Power BI Dashboard File
├── 📂 BlinkIT_Grocery_Data.xlsx               ← Raw Dataset (8,523 records)
│
├── 🖼️  Screenshots/
│   ├── home_page.png                          ← Dashboard Home Page
│   ├── dashboard_full.png                     ← Full Dashboard View
│   ├── kpi_total_sales.png                    ← KPI: Total Sales Card
│   ├── kpi_avg_sales.png                      ← KPI: Avg Sales Card
│   ├── kpi_no_items.png                       ← KPI: No of Items Card
│   ├── kpi_avg_rating.png                     ← KPI: Avg Rating Card
│   ├── filter_panel.png                       ← Filter Panel
│   ├── left_panel.png                         ← Left Analysis Panel
│   └── right_panel.png                        ← Right Analysis Panel
│
└── 📄 README.md                               ← Project Documentation
```

---

## 🚀 How to Use

**Prerequisite:** Power BI Desktop (free) — [Download here](https://powerbi.microsoft.com/desktop/)

```bash
# 1. Clone this repository
git clone https://github.com/noorazam7011-droid/blinkit-sales-analysis.git

# 2. Open the Power BI dashboard
#    → Launch Power BI Desktop
#    → File > Open > Blinkit_Sales_Analysis_Dashboard.pbix

# 3. On the Home page, click DASHBOARD to enter the analytics view
#    Shortcut: Hover over DASHBOARD → Press Enter + Right Mouse Key
```

**Navigating the Dashboard:**
1. Use **Outlet Type / Outlet Size / Item Type slicers** in the Filter Panel to drill into specific segments
2. Click **any bar, donut slice, or chart element** to instantly cross-filter all other visuals
3. Use the **metric toggle tabs** (Total Sales / Avg Sales / No of Items / Avg Rating) to switch chart context
4. Press **Reset** to clear all active filters and return to the full dataset view
5. Use the **Home** button to return to the landing page

---

## 💡 Business Recommendations

> **1. 🏪 Scale Supermarket Type 1 Format into Tier 2 & 3 Cities**
> This outlet type generates 65.8% of all revenue. Replicating the model in semi-urban markets — where demand already outperforms Tier 1 — presents a strong, low-risk expansion opportunity.

> **2. 🥗 Deepen Low Fat SKU Range Across All Categories**
> With 64.6% of sales coming from Low Fat products, expanding health-oriented SKUs in Dairy, Snacks, Frozen Foods, and Bakery directly aligns inventory investment with proven consumer preference.

> **3. 📅 Study and Replicate 2018-Era Outlet Success Factors**
> Outlets from 2018 show the highest sales in the establishment trend. Identifying what drove that cohort — location strategy, store format, staffing model — and applying those learnings to newer outlets could significantly accelerate their growth trajectory.

---

## 🙋 About the Analyst

<div align="center">

*This project was built as part of a data analytics portfolio, demonstrating end-to-end skills across data wrangling, visual storytelling, KPI design, and business insight generation using real-world quick-commerce retail data.*

**Skills Demonstrated:**
`Data Cleaning` · `Exploratory Data Analysis` · `Power BI` · `DAX` · `Power Query` · `Business Storytelling` · `KPI Design` · `Retail Analytics`

---

⭐ *If you found this project useful, please consider giving it a star!* ⭐

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/noorazam7011-droid)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/noor-azam-353862319)

---

<sub>📅 Project Year: 2024–2026 &nbsp;|&nbsp; 🗃️ Data: BlinkIT Grocery Dataset &nbsp;|&nbsp; 🛠️ Built with Power BI Desktop &nbsp;|&nbsp; 👤 Developed by Noor Azam</sub>

</div>
