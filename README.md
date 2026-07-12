# Blinkit Sales Analysis Dashboard 🛒📊

Welcome to the **Blinkit Sales Analysis Dashboard** project. This repository contains the data, Power BI dashboard, presentation slides, and key visual assets analyzing Blinkit's retail performance.

The objective of this analysis is to evaluate various business metrics—such as sales performance, customer satisfaction (ratings), and inventory metrics—to identify growth opportunities and optimize retail operations.

---

## 📈 Executive Summary & Key Metrics

Here are the high-level performance indicators derived from the analysis of **8,523 transactions**:

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Sales** | **$1,201,681.48** | Cumulative revenue generated across all outlets |
| **Average Sales** | **$140.99** | Average transaction size / sales per item sold |
| **Total Items Sold** | **8,523** | Count of individual product items purchased |
| **Average Rating** | **3.97 / 5.00** | Customer satisfaction score across outlets |
| **Unique Items** | **1,559** | Distinct product SKUs available in inventory |

### Key Performance Indicator (KPI) Cards
To visual representation of these metrics, see the KPI cards from the dashboard below:

| Sales | Average Sales | Number of Items | Rating |
| :---: | :---: | :---: | :---: |
| ![Total Sales](Images/Sales.png) | ![Average Sales](Images/Avg%20Sales.png) | ![Total Items](Images/Items.png) | ![Average Rating](Images/rating%20(1).png) |

---

## 🔍 Key Insights & Analysis

### 1. Sales by Product Category (Item Type)
Fresh produce and snacks represent the dominant drivers of Blinkit's revenue:
* **Top Performers**: **Fruits & Vegetables** ($178.1K) and **Snack Foods** ($175.4K) account for **~29.4%** of total revenue.
* **Secondary Drivers**: Household items ($136.0K), Frozen Foods ($118.6K), and Dairy ($101.3K) also clear the $100K sales threshold.
* **Highest Rated**: **Meat** has the highest customer satisfaction score at **4.02 / 5.00**, while Breads have the lowest at **3.88 / 5.00**.

| Item Type | Total Sales ($) | Average Sales ($) | Item Count | Avg Rating |
| :--- | :---: | :---: | :---: | :---: |
| Fruits and Vegetables | 178,124.08 | 144.58 | 1,232 | 3.96 |
| Snack Foods | 175,433.92 | 146.19 | 1,200 | 3.95 |
| Household | 135,976.53 | 149.42 | 910 | 4.00 |
| Frozen Foods | 118,558.88 | 138.50 | 856 | 3.97 |
| Dairy | 101,276.46 | 148.50 | 682 | 3.97 |
| Canned | 90,706.73 | 139.76 | 649 | 3.99 |
| Baking Goods | 81,894.74 | 126.38 | 648 | 3.98 |
| Health and Hygiene | 68,025.84 | 130.82 | 520 | 3.99 |
| Meat | 59,449.86 | 139.88 | 425 | 4.02 |
| Soft Drinks | 58,514.17 | 131.49 | 445 | 3.92 |
| Breads | 35,379.12 | 140.95 | 251 | 3.88 |
| Hard Drinks | 29,334.68 | 137.08 | 214 | 3.91 |
| Others | 22,451.89 | 132.85 | 169 | 3.95 |
| Starchy Foods | 21,880.03 | 147.84 | 148 | 3.92 |
| Breakfast | 15,596.70 | 141.79 | 110 | 3.93 |
| Seafood | 9,077.87 | 141.84 | 64 | 3.96 |

### 2. Product Fat Content Preference
Customers strongly prefer healthier options:
* **Low Fat** items contributed **$776,319.68 (64.6%)** of total sales.
* **Regular** items contributed **$425,361.80 (35.4%)** of total sales.
* Despite the higher volume of Low Fat purchases, the average sale size per transaction is virtually identical (Low Fat: $140.71 vs. Regular: $141.50).

### 3. Outlet Analysis (Location & Type)
* **Demographics**: **Tier 3** locations represent the largest market segment, bringing in **$472.1K (39.3%)**, followed by Tier 2 ($393.2K) and Tier 1 ($336.4K).
* **Store Format**: **Supermarket Type 1** is the highest-performing store type by a massive margin, contributing **$787.5K (65.5%)** of total revenue. Grocery Stores follow with $151.9K.
* **Establishment Age**: Outlets established in **1998** generated the highest sales ($204.5K), whereas newer formats settled uniformly around the $130K mark, except for 2011 which brought in $78.1K.

---

## 📁 Repository Structure

```tree
BLINKIT SALES ANALYSIS/
├── BlinkIT Grocery Data.csv   # Cleaned source dataset (8,523 rows)
├── Blinkit.pbix               # Interactive Power BI Dashboard project
├── Blinkit Analysis.pptx      # Presentation deck containing insights & KPIs
├── .gitignore                 # Excludes temp Excel/Power BI lockfiles
├── README.md                  # Detailed project documentation
└── Images/                    # Dashboard KPI screenshots & assets
    ├── Sales.png
    ├── Avg Sales.png
    ├── Items.png
    ├── rating (1).png
    └── background kpi.png
```

---

## 🛠️ How to Use This Project

### 1. View the Power BI Dashboard
To explore the interactive dashboard (which features visual filters for Fat Content, Item Type, Outlet Location, and Size):
* Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
* Double-click and open the file [Blinkit.pbix](Blinkit.pbix).
* Use the slicers to slice and dice the sales and rating data in real-time.

### 2. View the Presentation Slide Deck
* Open [Blinkit Analysis.pptx](Blinkit Analysis.pptx) in Microsoft PowerPoint or Google Slides.
* Present the deck to view high-level takeaways, summary graphs, and professional mockups of the dashboard.

### 3. Analyze the Raw Data
* Open [BlinkIT Grocery Data.csv](BlinkIT%20Grocery%20Data.csv) in Microsoft Excel, Google Sheets, or python pandas.
* The dataset features 12 attributes including item visibility, weight, sales, rating, and outlet characteristics.

---

## 📝 Data Dictionary

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| **Item Fat Content** | Text | Categories of fat levels (Low Fat, Regular) |
| **Item Identifier** | Text | Unique identifier for each product SKU |
| **Item Type** | Text | Product category (e.g., Dairy, Snack Foods) |
| **Outlet Establishment Year** | Integer | Year the store was opened |
| **Outlet Identifier** | Text | Unique ID representing the specific retail store |
| **Outlet Location Type** | Text | Regional tier category (Tier 1, Tier 2, Tier 3) |
| **Outlet Size** | Text | Size of the store layout (Small, Medium, High) |
| **Outlet Type** | Text | Classification of store format (Grocery, Supermarket) |
| **Item Visibility** | Float | The percentage of total display area allocated to the product |
| **Item Weight** | Float | Weight of the individual product |
| **Total Sales** | Float | Revenue generated from the item transaction |
| **Rating** | Float | Customer rating score for the transaction (1.0 to 5.0) |

---

## 🤝 Contributing & Support
If you have suggestions, questions, or want to build upon this dashboard:
1. Fork this repository.
2. Create a feature branch (`git checkout -b feature/NewInsights`).
3. Commit your changes (`git commit -m 'Add new charts'`).
4. Push to the branch (`git push origin feature/NewInsights`).
5. Open a Pull Request.

*Analysis created and structured by Antigravity AI.*
