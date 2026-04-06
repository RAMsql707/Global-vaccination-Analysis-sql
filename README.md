# Global-vaccination-Analysis-sql
Advanced SQL analysis of worldwide COVID-19 vaccination trends using window Functions and Conditional logic in oracle database.
Project Overview
Is project mein maine 200+ countries ka vaccination data analyze kiya hai. Maine Oracle SQL ke advanced features use karke ye pata lagaya ki kaunsi countries lead kar rahi hain aur kahan focus ki zaroorat hai.
Tech Stack
 Database:* Oracle SQL (Express Edition)
 Tool:* SQL Workshop / APEX
Functions:* Window Functions, Ranking, Conditional Logic
Key Insights & Queries
Global Ranking:* DENSE_RANK() ka use karke countries ko unke total doses ke basis par rank kiya.
Tier Categorization:* CASE WHEN logic se countries ko 'Elite', 'On Track', aur 'High Risk' mein baanta.
Performance Buckets:* NTILE(4) ka use karke data ko 4 groups mein divide kiya taaki top 25% performers identify ho sakein.
How to Run
 Download the Worldwide Vaccine Data.csv from this repo.
 Load it into your Oracle Database.
 Run the queries provided in vaccine_analysis_queries.sql.
