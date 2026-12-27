# Retail-Sales-Analytics-project_power-BI-Analysis
The Retail Sales Project is an end-to-end omnichannel retail analytics dataset spanning January 2023 through late 2026. It models transactional sales, customer demographics, product catalogs, physical store locations, sales representatives, product returns, and monthly regional sales targets across 5 Indian regions. 
Key Data Quality Issues to Clean (ETL Checklist)

Before loading into a dashboard or final reporting model, the following anomalies in the raw tables should be addressed:

Missing Values:
Sales_Raw: 5,446 missing SalesRepID (expected for ONLINE orders), 198 missing CustomerID, and 118 missing ProductID.
Customers_Raw: 49 missing Email and 31 missing Segment.
Products: 6 missing UnitCost entries.
Data Type & Formatting Inconsistencies:
OrderDate and UnitPrice in Sales_Raw are stored as mixed/text (object) formats (e.g., 18-07-2026 alongside 2026-07-26 00:00:00).
Inconsistent capitalization in categorical columns (e.g., Online vs. ONLINE in Channel, Delhi vs. delhi in City, TANVI DUBEY vs. Monika Kapoor in CustomerName).
Outliers & Invalid Entries:
Qty in Sales_Raw has a minimum of -5, which needs verification (potential returns or data entry errors).
RefundAmount in Returns has a maximum of 9,536,400 (far above the median of 82,134), indicating a likely outlier to inspect.
StoreID in Sales_Raw contains 29 unique values (ONLINE plus 28 physical stores), so an "ONLINE" dummy row should be added to the Stores dimension to preserve referential integrity.
