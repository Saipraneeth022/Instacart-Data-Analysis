# Instacart Data Analysis Project

This project showcases a complete **end-to-end data analysis** of the Instacart dataset, covering the journey from **raw data to insights and interactive visualizations.** The goal was to explore customer behavior, product demand, and ordering trends to generate business-driven insights.



Using **SQL, Python, Excel, and Power BI** cleaned, modeled, and analyzed the data across multiple tables. The analysis highlights:

**Ordering patterns** (peak days, hours, and reorder frequency).

**Customer behavior** (distribution of customers by order range, average days between orders, average orders per customer).

**Product-level insights** (top-selling products, customer favorites, product loyalty and reorder rates).

**Department & aisle trends** (most popular departments, high-demand aisles, and loyalty vs popularity mapping).

The final deliverable is an **interactive Power BI dashboard** that presents these insights in a clear and business-friendly format, demonstrating skills across **data cleaning, SQL joins, exploratory analysis, and visualization storytelling.**

## Skills Showcased  

- **Data Cleaning & Preparation**: Handled missing values, standardized data formats, and prepared datasets for analysis.  
- **SQL (Joins & Aggregations)**: Combined multiple tables, created summary tables, and performed aggregations to extract meaningful insights.  
- **Exploratory Data Analysis (EDA)**: Discovered patterns in customer orders, product demand, and reorder behavior using descriptive statistics.  
- **Data Visualization (Power BI)**: Built interactive dashboards to present customer behavior, top products, and department-level insights in a business-friendly format.  
- **Business Insights & Storytelling**: Translated raw data into actionable insights (e.g., identifying peak ordering times, high-demand products, and customer loyalty trends).  
- **End-to-End Pipeline**: Demonstrated the complete data workflow from **raw → cleaned → modeled → analyzed → visualized**.  



## Business Insights & Takeaways

### KPIs Summary  
- **Total Customers:** 206K unique users analyzed.  
- **Average Orders per Customer:** 10, showing moderate repeat engagement.  
- **Average Days Between Orders:** 11 days, indicating purchase frequency.  
- **Top-Selling Product:** Banana with 886K total orders.  
- **Customer Favorite:** Lactose Free Whole Milk with an 86% reorder rate.  
- **Product Loyalty:** 69% of products are reordered at least once, while 31% see no repeat purchases.  

---

### Ordering Patterns  
- **Day-of-Week Trends:** Sundays (601K orders) and Mondays (587K orders) are peak days, while midweek (Wed/Thu) shows the lowest activity. This suggests customers prefer shopping early in the week, useful for aligning promotions and stock planning.  
- **Hourly Trends:** Clear spikes during morning and evening hours, reflecting customer availability. These insights help optimize delivery slots, marketing campaigns, and staffing.  
- **Purchase Frequency:** On average, customers reorder every 11 days, showing a healthy level of engagement and providing a baseline for replenishment reminders or subscription models.  

---

### Customer Behavior  
- **Order Range Segmentation:** Most customers (107K) fall in the 0–10 orders range, while only 7K customers exceed 50+ orders. This indicates a large pool of occasional buyers and a small but valuable loyal segment.  
- **Engagement Levels:** With an average of 10 orders per customer, Instacart retains moderate repeat usage, highlighting opportunities for loyalty-building programs to increase lifetime value.  

---

### Products  
- **Top Products:** Bananas dominate with 886K orders, followed by other fresh produce like Organic Strawberries and Organic Baby Spinach. These staples drive consistent demand and should remain high-priority for inventory.  
- **Customer Favorites:** Lactose Free Whole Milk, with its 86% reorder rate, stands out as a highly loyal product. Items like this are crucial for retention and can be leveraged in cross-selling strategies.  
- **Reorder Distribution:** The majority of products have healthy reorder rates, with 69% being purchased more than once. This shows a strong loyalty base around core items but also highlights that nearly a third of products fail to generate repeat demand.  

---

### Departments & Aisles  
- **Top Departments:** Produce leads by a wide margin, followed by Dairy & Eggs, Snacks, Beverages, and Frozen foods. These categories dominate Instacart’s sales and are key to customer acquisition and retention.  
- **High-Demand Category:** Dairy & Eggs emerges as a consistently high-demand department, suggesting strong customer reliance on these staples.  
- **Popular Aisles:** Fresh fruits, fresh vegetables, packaged vegetables, yogurt, and milk top the list of aisles, showing that fresh and perishable items are central to customer baskets.  
- **Popularity vs Loyalty:** Fresh fruits and vegetables score high in both popularity and reorder rates, making them critical for customer satisfaction. Other aisles may have high volume but lower loyalty, indicating areas where quality or experience improvements could increase retention.

## 📊 Power BI Dashboard Snapshots  
Below are the dashboard visualizations created for this project, included here for reference.  

## 📊 Power BI Dashboard Snapshots  

### Page 1: Ordering Patterns & Customer Segmentation  
This page highlights overall ordering trends and customer activity.  
- Shows **peak ordering hours** and **days of the week**, with Sunday and Monday emerging as the busiest.  
- Displays **average days between orders (11)** and **total customers (206K)** as key KPIs.  
- Includes customer segmentation by **order range**, showing that the majority place fewer than 10 orders.

![Dashboard Page 1](/dashboard_images/dashboard_page1.jpg)


---

### Page 2: Products & Loyalty Metrics  
This page dives into product-level performance and customer loyalty.  
- **Top Seller:** Banana (886K orders), along with other leading fresh produce items.  
- **Customer Favorite:** Lactose Free Whole Milk with an 86% reorder rate.  
- Highlights the **average orders per customer (10)** as a KPI.  
- Shows the **distribution of product reorder rates** and percentage of products reordered (69%).
![Dashboard Page 1](/dashboard_images/dashboard_page2.jpg)

---

### Page 3: Departments & Aisles Analysis  
This page focuses on category-level trends across departments and aisles.  
- **Top Departments:** Produce, Dairy & Eggs, Snacks, Beverages, and Frozen dominate overall demand.  
- **High-Demand Department:** Dairy & Eggs highlighted as a key growth area.  
- **Popular Aisles:** Fresh fruits, fresh vegetables, yogurt, packaged vegetables, and milk stand out in order volume.  
- **Popularity vs Loyalty Analysis:** Aisles like fresh fruits and fresh vegetables are both highly popular and highly loyal, making them critical for customer satisfaction.
![Dashboard Page 1](/dashboard_images/dashboard_page3.jpg)

## 🚀 Conclusion  

### Challenges Faced  
- **Large Dataset Complexity:** Worked with multiple relational tables containing millions of rows, which made query optimization, joins, and data cleaning more challenging.  
- **Performance Issues:** Handling aggregations and joins at scale required careful use of SQL and efficient data modeling to avoid slow performance.  
- **Dashboard Optimization:** Ensuring Power BI visuals were both responsive and clear when connected to a large dataset required tuning and filtering strategies.  

### Learnings  
- Gained strong hands-on experience in **managing large-scale datasets**, improving both technical efficiency and problem-solving skills.  
- Learned how to design an **end-to-end data pipeline**: raw data → cleaning → modeling → analysis → visualization.  
- Understood the importance of **business context** when interpreting data — not just analyzing numbers, but connecting them to meaningful insights.  

### How I Overcame the Challenges  
- Used **SQL joins and aggregations** strategically to break down complex queries into smaller, more manageable steps.  
- Leveraged **Power BI filters, slicers, and summary tables** to make the dashboard efficient and scalable.  
- Applied **incremental testing and validation** — checking results at each stage to ensure accuracy before moving to the next step.  
- Focused on **data storytelling**, which helped transform technical outputs into clear, business-friendly insights.  

Overall, this project strengthened my skills in **SQL, Power BI, and data storytelling**, while also giving me real-world exposure to handling **large-scale, complex datasets**.  

## Dataset
The Instacart dataset is too large to upload to GitHub.  
You can download it from the official Kaggle page:  
[Instacart Market Basket Analysis Dataset](https://www.kaggle.com/c/instacart-market-basket-analysis/data)

