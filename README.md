# superstore-powerbi-dashboard
Superstore Sales & Profitability Dashboard (2014–2017)

Interactive 2-page Power BI report built on the Kaggle Superstore dataset (9,994 rows) to track sales performance and identify discount-driven profit losses.

Dashboard Preview

superstore_demo.mp4(a demo video) : https://github.com/user-attachments/assets/f4e35713-2423-4794-883b-ce32da774da5 or https://drive.google.com/file/d/1pwKWqCuqvW-7QiZg2BFUmS7uomsw5fAI/view?usp=sharing


Data Model & DAX

• Power Query: Cleaned date columns using US locale parsing and split the flat CSV into a star schema: Orders (fact table) linked via one-to-many relationships to Customers, Products, and a dedicated CalendarDate table.
• Core Measures (_Measures): Total Revenue, Total Profit, Total Orders (DISTINCTCOUNT), Avg Order Value (DIVIDE), Profit Margin %, Previous Month Revenue (CALCULATE + DATEADD), MoM Growth %, Loss-Making Orders, and Avg Discount %.

Key Findings & Recommendations

• Overall Performance: Generated $286K Total Profit across 5K orders (12.5% Profit Margin %).
• Discount Drag: 1K orders recorded negative profit across 2014–2017 at a 15.6% average discount, led by Tables, Bookcases, and Supplies.
• Action: Cap flat percentage discounts on loss-making sub-categories and test bundle pricing instead of steep markdowns.

Files Included

• sales_project_v1.pbix — Full Power BI Desktop workbook

• https://drive.google.com/file/d/1pwKWqCuqvW-7QiZg2BFUmS7uomsw5fAI/view?usp=sharing — 77-second interactive walkthrough
