# 🏬 Retail Sales Dashboard | Excel | Power BI

An interactive Power BI dashboard that analyzes retail sales across Electronics, Furniture, and Home Appliance products to show which products, categories, and payment methods drive revenue and profit.

## 🎯 Business Questions

- Which products and categories generate the most revenue and profit?
- How do revenue and profit change month to month?
- How much do discounts affect overall profitability?
- How do customers pay (cash vs. credit), and how does that affect revenue?

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | ~107M |
| Total Profit | ~56M |
| Profit % | 52.4% |
| Average Discount | 4.09% |
| Total Quantity Sold | 5,231 units |
| Total Orders | 2,504 |

## 🔍 Key Insights & Recommendations

| Insight | Recommendation |
|---|---|
| **AC** is the top product, with ~27M revenue and ~14.5M profit. | Keep AC well stocked, especially before peak demand, and use it as the anchor for promotions. |
| **Electronics** drives ~58% of revenue (62M), **Furniture** ~32% (34M), and **Home Appliance** ~11% (12M). | Protect Electronics margins, and bundle Home Appliance items with Electronics to grow the smallest category. |
| **Sofa**, **Laptop**, and **Mobile** follow AC in revenue. | Make these the next priority for inventory and marketing. |
| **Electric Kettle** has the lowest revenue (~0.6M). | Review pricing and visibility, or bundle it with higher-selling appliances. |
| **March** has the highest monthly revenue, and **February** the lowest. | Plan campaigns and stock around March, and use promotions to lift February. |
| **Cash** accounts for most orders (~76%). | Offer small incentives for credit/digital payments if reducing cash handling is a goal. |

## 🧰 Tools & Skills Used

- **Power BI Desktop**: data modeling, visuals, slicers, interactivity
- **DAX**: measures for Total Revenue, Total Profit, Profit %, Average Discount
- **kaggle**,**Excel**: data source and cleaning 

## 🖥️ Dashboard Features

- KPI cards for revenue, profit, profit %, average discount, and quantity
- Top 10 products by revenue
- Revenue share by category (donut chart)
- Product-level table with profit, revenue, and quantity
- Monthly profit and monthly sales trend charts
- Slicers for **Order Date**, **Payment Method**, and **Category**

## 📂 Dataset

`Retail_Sales_data.xlsx`: 2,504 orders with 11 columns (Order_ID, Order_Date, Customer_ID, Product, category, Quantity, Price, Revenue, Profit, Payment Method, Discount).
