Project Goal

The goal of this project was to transform raw sales data from multiple source files into an interactive management dashboard that supports data-driven business decisions. The dashboard enables users to monitor key sales KPIs, including total sales, number of transactions, average transaction value, and sales target attainment. It also allows users to analyze sales trends over time, evaluate product category performance, identify the categories with the highest and lowest contributions to total revenue, and monitor progress toward sales targets. These insights support decisions related to sales strategy, category performance improvement, product portfolio optimization, and sales target management.

Data Source

The dataset contains fictional sample sales data created for analytical purposes. It represents the sales performance of five fictional retail stores. No real company or customer data was used in this project

Dataset Overview

The dataset was provided in separate monthly Excel files:

<img width="975" height="202" alt="image" src="https://github.com/user-attachments/assets/dd38d6f0-7b19-4911-a45b-39f9b16c6d8d" />

 

After merging all files, the final dataset contained 10,171 records.

Each row represents aggregated sales data for a specific product category on a given date, including sales value, number of transactions, region, and payment method.
The source data included the following information:
•	sales date,
•	product category,
•	sales value,
•	number of transactions,
•	region,
•	payment method.
After cleaning and transforming the data in Power Query, I loaded the dataset into Excel, where additional calculated columns and business metrics were created for further analysis and dashboard development.

Project Description

In this project, I analyzed sales data from five physical stores. The data came as separate monthly source files containing the product category, sales value, number of transactions, and region.

My aim was to prepare a complete analytical process that included:

•	combining data from multiple files into a single dataset,
•	cleaning and standardizing the data,
•	creating calculated columns to support the analysis,
•	preparing pivot tables,
•	building an interactive sales dashboard,
•	deriving business insights and recommendations from the analysis.


Technologies

Microsoft Excel
Power Query
Microsoft Copilot

Scope of Use

I combined data from multiple monthly files.
I cleaned and transformed the data.
I standardized the data structure.
I analyzed sales performance and developed key performance indicators (KPIs).
I built a management report in the form of a dashboard.

Importing, Combining, and Transforming Source Data with Power Query

The first step was to combine the monthly sales files into a single, consistent dataset. I used Power Query to automate the import and transformation, so the process can be refreshed when new files are added.

The main steps were:

•	I imported all the files from the source folder, excluding the file with sales targets, and combined them using a sample file as a template.
•	I removed unnecessary columns, promoted the first row to headers, and expanded the data into a tabular format.
•	I standardized the "Forma płatności" (Payment Method) column by converting the text to lower case and correcting typos and inconsistent spellings.
•	I added a Store Name column based on the source file name (without the ".xlsx" extension), so I can analyze results by store.
•	I assigned the appropriate data type to each column before loading the data into Excel.

<img width="975" height="522" alt="image" src="https://github.com/user-attachments/assets/588201c5-a8d2-4363-b37d-c2b1023c7824" />

 




Result: 10,171 rows were loaded into Excel, matching the total number of records in the source files.



<img width="975" height="263" alt="image" src="https://github.com/user-attachments/assets/3cfb514d-9e0c-4b9b-98a7-d68ddb3fd41c" />

 

Creating Calculated Columns and Analyzing Data with Pivot Tables in Excel

I added the following calculated columns to support the analysis:

Sales target

Assigns a sales target to each record based on its product category, using XLOOKUP and a reference table of category targets. Sales values alone do not show whether a result is good or bad; comparing them with a target does.

 <img width="975" height="160" alt="image" src="https://github.com/user-attachments/assets/f6fa7ea2-42bc-4ba1-a21f-4a0268b57f29" />


Sales Target Achievement (%)

Shows the percentage of the sales target achieved by each record. Because categories have different targets, this percentage lets me compare all of them on one scale.


<img width="975" height="183" alt="image" src="https://github.com/user-attachments/assets/1490a49b-271d-447f-abb3-364ba572bf16" />



Average transaction value

Shows the average value of a single transaction (total sales divided by the number of transactions). It helps me understand customer behavior, because the same revenue can come from a few large purchases or many small ones.


<img width="975" height="146" alt="image" src="https://github.com/user-attachments/assets/dac35a20-538d-4a2f-a019-2ed378eb8195" />


Sales by Category

Shows total sales for each product category, calculated with SUMIFS. It identifies the categories that generate the largest share of total revenue.

<img width="975" height="135" alt="image" src="https://github.com/user-attachments/assets/55247341-09d6-404b-86b7-5a6b098fb5b7" />

Category Share of Total Sales
 
Shows each category's percentage share of total sales. It shows the real impact of each category on revenue, regardless of its absolute sales value.

<img width="975" height="113" alt="image" src="https://github.com/user-attachments/assets/46e108a5-5d68-4e69-a9a2-7ad10bf5b92d" />


Store Share of Total Sales

Shows each store's percentage share of total sales, calculated with SUMIFS and SUM. It identifies the locations that generate the most revenue.
 
<img width="975" height="109" alt="image" src="https://github.com/user-attachments/assets/26bff382-530e-4104-930a-11371a01675f" />

Next, to summarize and aggregate the data, I created a pivot table that groups the results by product category. The analysis covered total sales value, number of transactions, average transaction value, and each category's percentage share of the company's total sales.

Using the "% of Grand Total" calculation allowed me to identify the categories with the largest contribution to total sales. This table is the basis for the later data visualization in the management dashboard and for my business conclusions.

<img width="975" height="226" alt="image" src="https://github.com/user-attachments/assets/bbd00fff-8162-4d57-a400-1598eb0994b3" />


Data validation

In the next stage of the project, I applied data validation to improve the quality and consistency of the data used in the analysis.
While analyzing the source data, I noticed inconsistencies in the "forma płatności" (payment method) column. The same payment method was written in different ways, for example:
•	karta (card)
•	card
•	gotówka (cash)

These inconsistencies could lead to errors in pivot tables, reports, and analyses of payment method distribution.
First, I standardized the existing data by replacing all occurrences of "card" with "karta". Then I used the Data Validation function to create a drop-down list that contains only the correct values:

•	karta (card)
•	gotówka (cash)
This ensures that users can only select predefined values, reducing the risk of incorrect or inconsistent data entry.

<img width="975" height="337" alt="image" src="https://github.com/user-attachments/assets/a9c7fcfa-e2ee-4a29-91ce-72d6f1146677" />

 
Building the Management Dashboard

In the next step, I built an interactive management dashboard that shows the most important sales indicators in one place. The dashboard transforms detailed source data and pivot table results into a clear report that supports business decision-making.
When designing the dashboard, I used the calculated columns and pivot tables I had prepared earlier. They were the basis for presenting key information about sales, achievement of sales targets, and the structure of revenue.
I designed the dashboard so that I can quickly assess sales results, monitor progress toward targets, and spot the most important sales trends.

 <img width="975" height="596" alt="image" src="https://github.com/user-attachments/assets/7bd5593e-00fa-4289-bda3-c5ef75cf9adc" />


The final dashboard combines all key sales information in a single management view, allowing decision-makers to evaluate business performance without reviewing multiple worksheets.
The top section contains KPI cards showing total sales (PLN 7.2M), number of transactions (44,742), sales target achievement (47%), and average transaction value (PLN 174.64). These indicators provide a quick overview of overall business performance.
The sales trend section shows monthly sales performance throughout the year, making it easier to identify seasonal patterns and periods of sales growth or decline.
The dashboard also includes key business insights, highlighting the month with the highest sales, the month with the lowest sales, the best-performing product category, and overall sales target achievement.
The category performance section presents sales results by product category, including sales value, number of transactions, average transaction value, and share of total sales. The accompanying chart helps quickly identify the categories that contribute most and least to company revenue.
This dashboard serves as the primary management report, while the remaining worksheets contain the supporting calculations, data transformations, and pivot tables used to build the final solution.

Business Conclusions

1. Electronics is the Largest Sales Category

The Electronics category generated 26.78% of total sales, making it the largest contributor to company revenue. Together with Clothing (22.71%), these two categories account for nearly half of the network's total sales.
Business recommendation: As these categories account for a significant share of total revenue, their stock availability and sales target attainment should be closely monitored. Any significant decline in sales within these product groups could have a substantial impact on overall business results.

2. Toys and Gifts Has the Lowest Share of Total Sales

The Toys and Gifts category accounts for only 3.96% of total sales, the lowest result among all analyzed categories.
Business recommendation: Before introducing additional marketing activities, the reasons for the low sales performance should be investigated. The category's results may be influenced by seasonality, product assortment, or customer demand. Sales volume alone is not enough to assess business value, as a category with low sales may still generate attractive profit margins.

3. Sales Target Attainment Is Significantly Below Expectations

Overall sales target attainment reached only 47%, meaning that the company achieved less than half of its planned sales targets. 
Business recommendation: A detailed review should be conducted to determine whether the sales targets were realistic and aligned with market conditions. Additional analysis by category and month could help identify the areas responsible for the low overall performance.

4. December Sales Were Significantly Higher Than February Sales

Sales grew from PLN 482,653 in February to PLN 760,359 in December, representing an increase of approximately 57.5%.
Business recommendation: Further analysis should be conducted to identify the factors driving this increase. These may include seasonal demand, promotional campaigns, or changes in product assortment. Understanding these factors could help replicate successful actions in future periods.

5. Average Transaction Value Indicates Potential to Increase Basket Size

The average transaction value was PLN 174.64 across the analyzed period.
Business recommendation: There may be an opportunity to increase revenue by increasing the average transaction value. Possible actions include cross-selling complementary products, product bundles, and promotions 
encouraging customers to purchase additional items.

Key Project Results

•	Combined sales data from multiple source files into a single dataset using Power Query.

•	Cleaned, transformed, and standardized the data to improve consistency and reliability.

•	Created calculated columns and business metrics using Excel functions such as XLOOKUP and SUMIFS.

•	Built pivot tables to analyze sales distribution, category performance, and sales target attainment.

•	Applied data validation to improve data quality and reduce the risk of inconsistent input values.

•	Developed an interactive management dashboard presenting key KPIs, sales trends, and category-level insights.

•	Generated business insights and recommendations to support data-driven decision-making.

