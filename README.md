📊 Data Modeler Project (Power BI)
Project Title

Data Modeler – Designing a Normalized Star Schema in Power BI

Project Objective

This project focuses on designing and implementing a structured relational data model in Power BI using normalized datasets. The primary goal is to understand and apply core data modeling concepts such as table relationships, cardinality, star and snowflake schema design, inactive relationships, and hierarchical structures.
All modeling activities were performed using Power Query and Model View, without relying on DAX calculations.

Data Sources

The project uses the following Excel files as source data:

Sales_Fact.xlsx

Customer_Dim.xlsx

Product_Dim.xlsx

Region_Dim.xlsx

Date_Dim.xlsx

Returns_Fact.xlsx

Each file represents either a fact table or a dimension table and was imported into Power BI through Power Query.

Data Preparation (Power Query)

The following data preparation steps were applied:

Imported all Excel datasets into Power Query

Removed blank rows and promoted the first row as column headers

Renamed queries and columns to maintain consistency and readability

Applied appropriate data types (numeric, date, and text)

Loaded the cleaned and structured tables into the Power BI data model

Data Model Design

The data model was designed using a Star Schema approach:

Sales_Fact was implemented as the central fact table

Dimension tables (Customer, Product, Region, and Date) were directly connected to Sales_Fact

Returns_Fact was modeled as an additional fact table to capture return-related transactions, extending the model while preserving clarity

All relationships were manually created to reflect proper primary and foreign key mappings

Relationships and Cardinality

Key relationship configurations include:

All dimension-to-fact relationships were defined as one-to-many (1:*)

Single-direction cross-filtering was applied to maintain predictable filter behavior and enhance performance

An inactive relationship was intentionally created between Returns_Fact and Date_Dim using the ReturnDateKey to demonstrate handling multiple date relationships within the same model

Hierarchies and Model Enhancements

To improve usability and navigation, the following hierarchies were created:

Date_Dim: Year → Quarter → Month → Date

Region_Dim: Country → State → City

Product_Dim: Category → Subcategory → Product Name

Relevant data categories were also assigned to geographic and descriptive fields.

Model Verification

A Matrix visual was used to validate the correctness of the data model by analyzing:

Sales performance by Product Category and Region

Return activity by Fiscal Year

Revenue distribution across Customer Segments

These checks confirmed that relationships, filters, and hierarchies functioned as expected.

Challenges Faced and Resolution

An ambiguous relationship issue emerged due to multiple connections between the fact tables and the Date_Dim table. This was resolved by keeping the Sales_Fact–Date_Dim relationship active and setting the Returns_Fact–Date_Dim relationship as inactive.
This approach ensured accurate filter propagation while aligning with industry-standard dimensional modeling practices.

👤 Author

Nandish Patel B.Tech in AI & ML (2028) Diploma in Information Technology ETL | Power BI | Data Analytics

📄 License

This project is intended for educational and internal evaluation purposes only.
