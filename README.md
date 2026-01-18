## Sales Performance KPI Report
End-to-end Power BI report using a star-schema model, custom date hierarchies, and DAX measures to analyse orders, revenue, and profit across time, stores, and product categories.

##### Tools used in this project: Excel, Power BI
###### Started with 4 source datasets for products, calendar, sales, and stores. To prepare for the analysis, I connected and profiled these CSV data sources (sales, products, stores, calendar), validated data types such as currency (using Replace Values tool) and date fields (updating US date format to UK date format through the Using Locale function), and checked for errors or empty values (using the Column Quality tool).
<img width="620" height="59" alt="Column quality tool for data validation" src="https://github.com/user-attachments/assets/c3a474de-00d3-4a14-8224-076e632c7909"/>

###### One of the data profiling tasks I did was to use Power Query's Column Profile tool to plot the value distribution of a selected column - this returns a count of distinct and unique values such as the MIN and MAX.
<img width="608" height="317" alt="Column statistics (MIN and MAX), Value distribution" src="https://github.com/user-attachments/assets/1fb086db-a192-4c88-b24f-5ca9292804d6" />

###### To support drill-down analysis, I also created a custom date hierarchy (date, start of week, start of month) for more granular navigability. This allows the user to see monthly KPIs, but also view specific weeks and dates, which can be helpful in investigating why a metric might have gone up or down.
<img width="196" height="121" alt="Created a date hierarchy" src="https://github.com/user-attachments/assets/41ddff3f-dd0f-401f-be83-1a012cba7a94" />

###### I then designed a star-schema data model, defining relationships between the four data tables by their respective primary and foreign keys.
<img width="466" height="284" alt="Creating relationships by connecting primary to foreign keys within each table" src="https://github.com/user-attachments/assets/d7465a53-fbf6-4216-bd5c-0608f4a371af" />

###### After confirming that the data was clean and ready for analysis, I created calculated columns and measures using Power Query and DAX enable a more in-depth analysis of revenue, profit, and orders over time.
<img width="530" height="146" alt="DAX-calculated Cost Column, and calculated Price, Revenue and Profit" src="https://github.com/user-attachments/assets/13c2836b-25ac-43ca-9b85-be3ae6a02978" />

###### Finally, I built an interactive Power BI report with KPI cards, slicers, and category/time trend visuals to analyse business performance by store location and product category. This allowed me to exercise data modelling best practices (e.g. hiding foreign keys from report view).
<img width="524" height="288" alt="Full completed dashboard" src="https://github.com/user-attachments/assets/5a70faa2-4272-489b-ae8b-47ad4bc04f53" />

[Link to interactive KPI dashboard](https://app.powerbi.com/view?r=eyJrIjoiNDYyOGYzYjMtYWEzMi00YzYwLWIxOTgtNjMwNGU5MzkzMTAwIiwidCI6ImYzMzE3MDQxLTRjMzYtNDQ2Ni1iNmIzLTdiZDdjNTYxZWM3YyJ9&embedImagePlaceholder=true)



