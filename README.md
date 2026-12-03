Real Estate Analytics Dashboard using Power BI
1. Project Title
Real Estate Analytics Dashboard using Power BI

2. Project Overview
The Real Estate Analytics Dashboard is developed using Microsoft Power BI to analyze and visualize real estate sales data. The dashboard provides insights into house prices based on the number of bedrooms, bathrooms, waterfront status, and living area. It also uses geographical visualization to display property locations and provides important price-related information through card visuals.

3. Objective
The main objectives of this project are:

To analyze real estate property sales data.
To compare average house prices based on bedrooms and bathrooms.
To understand the impact of waterfront properties on house prices.
To visualize property locations using a map.
To display important property and price information using cards.
To provide interactive filtering for better data exploration.
4. Tools and Technologies Used
Microsoft Power BI Desktop
Power Query Editor
Data Modeling
DAX (Data Analysis Expressions)
Power BI Visualizations
5. Dataset and Tables Used
FactPropertySales
Contains property sales information, including:

ID
SaleDate
Price
PropertyAge
PricePerSqFt
DimProperty
Contains property-related details, including:

Bedrooms
Bathrooms
Living Area
Lot Area
Floors
Waterfront
View
Condition
Grade
Year Built
Renovation Year
ZIP Code
Latitude
Longitude
DimDate
Contains date-related information used for time-based analysis, including:

Date
Year
Month
Month Name
Quarter
Day
6. Operations Performed in Power BI
6.1 Data Import
Imported the real estate sales dataset into Power BI.
Loaded the dataset into Power Query Editor for data preparation.
6.2 Data Cleaning and Transformation
Checked the dataset for missing and invalid values.
Changed column data types where required.
Created additional date-related columns using the SaleDate field.
Created SaleYear, SaleMonth, SaleMonthName, SaleQuarter, and SaleDay columns.
Filtered out records where bedrooms or bathrooms were zero.
6.3 Created Fact Table
Created a table named FactPropertySales containing the main property sales information.

Kept important columns such as:

ID
SaleDate
Price
PropertyAge
PricePerSqFt
6.4 Created Dimension Table
Created DimProperty to store property-related details.

Used the Reference option in Power Query.
Selected the required property columns.
Removed duplicate property records based on ID.
6.5 Created Date Dimension
Created a separate DimDate table to support date-based analysis.

Added date attributes such as year, month, month name, quarter, and day.

6.6 Data Modeling
Organized the data using a fact and dimension table structure.
Used the property ID to connect property information with sales records.
Organized date-related information using the date dimension.
7. Dashboard Visualizations
7.1 Average House Price by Bedrooms
Created a Clustered Column Chart.
Used Bedrooms on the X-axis.
Used Average House Price on the Y-axis.
Compared house prices based on the number of bedrooms.
7.2 Average House Price by Bathrooms
Created a Clustered Column Chart.
Used Bathrooms on the X-axis.
Used Average House Price on the Y-axis.
Analyzed how house prices vary according to the number of bathrooms.
7.3 Average House Price by Waterfront Status
Created a Clustered Column Chart.
Used Waterfront Status on the X-axis.
Used Average House Price on the Y-axis.
Compared the prices of waterfront and non-waterfront properties.
7.4 Living Area Slicer
Added a numeric slicer using the sqft_living field.
Configured the slicer using the Between option.
Enabled filtering based on the living area range.
7.5 Average House Price Card
Created a Card visual to display the average house price.

7.6 Average Year Card
Created a Card visual using the Year field from the DimDate table.

7.7 Maximum House Price Card
Created a Card visual to display the maximum property price.

7.8 Property Location Map
Created a Map visualization.
Used Latitude and Longitude to identify property locations.
Used Price to represent property values through map bubbles.
Added Bedrooms, Bathrooms, and Waterfront as tooltip information.
7.9 Dashboard Title
Added a text box with the heading REAL ESTATE ANALYTICS DASHBOARD.

8. Formatting and Customization
Applied a dark theme to the dashboard.
Customized chart titles and font sizes.
Adjusted the positions and sizes of visuals.
Configured the report page using Fit to Page.
Enabled visual interactions and filtering.
Customized the dashboard layout for better presentation.
9. Power BI Concepts Learned
Data Import and Transformation.
Power Query Editor.
Data Cleaning.
Creating Fact and Dimension Tables.
Removing Duplicate Records.
Creating Date Dimensions.
Data Modeling.
Creating Clustered Column Charts.
Creating Card Visuals.
Creating Map Visualizations.
Adding Numeric Slicers.
Dashboard Formatting and Customization.
10. ScreenShot
Screenshot 2026-11-26 210956
11. Conclusion
The Real Estate Analytics Dashboard provides a clear understanding of property sales and house prices using Microsoft Power BI. It helps compare average house prices based on bedrooms, bathrooms, and waterfront status. The map visualization provides geographical insights into property locations, while card visuals display important price information. The living area slicer allows users to filter and explore properties based on their requirements.

The project demonstrates how Power BI can be used to transform raw real estate data into meaningful visual insights.

Note
The dashboard descriptions above are based on the report details discussed for this task. The data-cleaning and star-schema operations follow the real-estate workflow previously described. Before submission, verify the exact transformations in Power Query's Applied Steps and the relationships in Model View.

