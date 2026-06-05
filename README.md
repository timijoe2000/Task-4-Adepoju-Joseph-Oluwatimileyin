# Task-4-Adepoju-Joseph-Oluwatimileyin
Project 4 — Power BI Dashboard

Project Overview
This project involved designing and building an interactive Power BI dashboard to visualize insights from the DecodeLabs e-commerce sales dataset. The dashboard presents key business metrics, trends, and performance indicators in a clean, professional layout — enabling data-driven decision making at a glance.
Objectives
	•	Build an interactive multi-visual dashboard in Power BI Desktop
	•	Create DAX measures for KPIs and calculated metrics
	•	Visualize sales performance, customer behaviour, and order trends
	•	Design a professional dashboard suitable for executive reporting
  
DAX Measures Created
-- Total Revenue
Total Revenue = SUM('Cleaned Data'[TotalPrice])

-- Total Orders
Total Orders = COUNTROWS('Cleaned Data')

-- Total Customers
Total Customers = DISTINCTCOUNT('Cleaned Data'[CustomerID])

-- Average Order Value
Avg Order Value = AVERAGE('Cleaned Data'[TotalPrice])

-- Total Quantity Sold
Total Quantity = SUM('Cleaned Data'[Quantity

🔍 Key Dashboard Insights

 Total Revenue  $1.26M 
 Total Orders  1,200 
 Total Customers  1,189 
 Average Order Value  $1.05K 
 Total Quantity Sold  3,535 
 Delivery Rate  19.25% 
 Cancellation Rate  20.83% 
 Top Product by Revenue  Chair — $195,620.11 
 Top Referral Channel  Instagram — $275,285.45 
 Best Coupon  FREESHIP — $1,070.41 avg order 

 Tools Used

Power BI Desktop  Dashboard development 
DAX (Data Analysis Expressions)  Custom measures and KPIs 
Power Query  Data transformation 
Microsoft Excel  Source data 

Skills Demonstrated
	•	Data modelling in Power BI
	•	DAX formula writing for KPIs and calculated measures
	•	Dashboard design and layout planning
	•	Data storytelling through visual selection
	•	Professional colour theming and formatting

  👤 Author
Timi Joe
Data Analytics Intern — DecodeLabs
B.Sc Public Administration, Lagos State University
