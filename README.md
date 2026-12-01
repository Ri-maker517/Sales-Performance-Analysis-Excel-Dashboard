<div align="center">

# 🛒 Sales Dashboard – Excel Project

### Interactive sales analysis built with Pivot Tables, Pivot Charts, Slicers & Timelines

Analysis of **1,000 e-commerce orders** (10 Apr 2025 – 09 Apr 2026) across categories, brands, states, payment methods and order channels.

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Pivot Tables](https://img.shields.io/badge/Pivot%20Tables-1F3A5F?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interactive%20Dashboard-2E75B6?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

<img src="images/sales-insights.png" alt="Sales Dashboard Insights" width="100%">

</div>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Screenshots](#-screenshots)
- [Key KPIs](#-key-kpis)
- [Key Insights](#-key-insights)
- [Dashboard Features](#-dashboard-features)
- [Workbook Structure](#-workbook-structure)
- [Dataset](#-dataset)
- [Tools & Skills](#-tools--skills)
- [Repository Structure](#-repository-structure)
- [How to Use](#-how-to-use)
- [Author](#-author)

---

## 📌 Project Overview

This project turns raw order data into an interactive **Excel sales dashboard**. It helps answer questions such as:

- How much are we selling, and how does it change month to month?
- Which categories, products, brands and states drive revenue?
- Which payment methods and order channels do customers prefer?
- How fast are orders delivered, and how are customers rating them?
- What share of orders is returned?

## 🖼️ Screenshots

### Sales Overview
![Sales Overview](images/sales-insights.png)

### Channel, Returns & Top Products
![Sales Breakdown](images/sales-breakdown.png)

> The charts above are generated from the dataset in this repository. The interactive version (slicers, timeline, treemap and map charts) is inside [`dashboard/Sales_Dashboard.xlsx`](dashboard/Sales_Dashboard.xlsx).

## 📊 Key KPIs

| 💰 Total Sales | 📦 Total Orders | 🧾 Units Sold | 🛍️ Avg Order Value | 🚚 Avg Delivery | ⭐ Avg Rating | ↩️ Return Rate |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **₹8.07 Cr** (80.66M) | **1,000** | **2,918** | **₹80,660** | **5.46 days** | **3.00 / 5** | **49.8%** |

## 🔍 Key Insights

- **Electronics dominates:** ~70.6% of total sales (₹56.9M), followed by Fashion (20.8%) and Accessories (8.6%).
- **Peak month:** **December 2025** with ~₹8.4M in sales.
- **Top brands:** Dell and Sony lead with ~₹9.5M each; Adidas is the lowest (~₹6.1M).
- **Top states:** Maharashtra (₹22.5M) and Punjab (₹18.7M) together contribute about half of sales.
- **Region:** North contributes the most (~60%), followed by West and South.
- **Channel:** Mobile App (50.9%) is slightly ahead of Website (49.1%).
- **Payments:** UPI is the most used method (26.5%), with all four methods close to each other.
- **Top product:** Keyboard (₹10.3M), followed by Headphones and Watch.

## 🛠️ Dashboard Features

- **KPI cards** – total sales, average delivery days, average rating
- **Slicers** – Category, Order Channel, Region, Gender
- **Timeline slicer** – filter by Order Date
- **Pivot Charts** – monthly sales, brand, payment method, return status
- **Doughnut / Pie charts** – order channel and payment split
- **Treemap** – category and product contribution
- **Map chart** – state-wise sales

## 🗃️ Workbook Structure

| Sheet | Purpose |
|---|---|
| `Dashboard Data` | Raw order data (1,000 rows × 26 columns) |
| `Data Check` | Planning sheet – which field becomes which visual |
| `KPIS` | Pivot tables powering the KPIs and charts |
| `Deshboard Creation` | Final interactive dashboard |
| `Annual Report` | Formatted monthly sales report with summary tables |

## 🗂️ Dataset

Source sheet: **`Dashboard Data`** – 1,000 orders, 26 columns.

| Category | Columns |
|---|---|
| Order | OderID, OrderDate, Status, ReturnStatus |
| Customer | CustomerID, CustomerName, Gender, Age |
| Product | Product, Category, SubCategory, Brand |
| Pricing | Quantity, UnitPrice, Discount, DiscountAmount, Tax, ShippingCost, TotalAmount |
| Sales channel | PaymentMethod, OrderChannel |
| Location | City, State, Region |
| Experience | DeliveryDays, Rating |

## 🧰 Tools & Skills

- **Microsoft Excel** – Pivot Tables, Pivot Charts, Slicers, Timelines, Treemap & Map charts
- **Skills:** Data Cleaning · Data Analysis · KPI Design · Dashboard Design · Business Insights

## 📁 Repository Structure

```
Sales-Dashboard-Excel/
├── dashboard/
│   └── Sales_Dashboard.xlsx
├── images/
│   ├── sales-insights.png
│   └── sales-breakdown.png
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 How to Use

1. Download or clone the repository
   ```bash
   git clone https://github.com/<your-username>/Sales-Dashboard-Excel.git
   ```
2. Open `dashboard/Sales_Dashboard.xlsx` in **Microsoft Excel 2016 or later** (treemap and map charts need Excel 2016+; slicers and timelines work best in the desktop app).
3. Go to the **Deshboard Creation** sheet and use the slicers and timeline to explore the data.
4. Refresh the pivot tables after changing data: **Data → Refresh All**.

## 👤 Author

**Your Name**
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">⭐ If you found this project useful, please give it a star! ⭐</div>
