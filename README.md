# Dock Stockout & Rebalancing Intelligence

### Lyft -- Citi Bike Operational Analytics

A data analytics and business intelligence project exploring Citi Bike
ride behaviour, station-level demand, and potential bike redistribution
opportunities using MySQL, Excel, Power Query, Power BI, and DAX.

------------------------------------------------------------------------

## Author Details

  Field                       Details
  --------------------------- ------------------------------------------
  **Student Code**            `[Enter Student Code]`
  **Student Name**            `[Enter Student Name]`
  **Training Organization**   `[Enter Training Organization]`
  **Course**                  `[Enter Course Name]`
  **Project Name**            Dock Stockout & Rebalancing Intelligence

> Replace the bracketed placeholders with your correct details before
> publishing.

## Project Overview

This project analyses Citi Bike trip records to understand customer
behaviour, station-level demand, bike usage patterns, and potential
station imbalances. The goal is to transform raw bike-sharing trip data
into insights that can support operational monitoring and bike
redistribution planning.

The analysis uses a selected sample of **September 2026 Citi Bike trip
data**. The first 10,000 records were selected; after cleaning and
filtering, the final dataset contained **9,988 ride records**.

## Company Overview

Citi Bike is a public bicycle-sharing system operating in New York City.
It provides residents and visitors with access to shared bicycles
through a network of docking stations. Lyft is associated with Citi
Bike's operation and mobility services. Trip data can reveal customer
usage patterns, high-demand stations, and travel trends useful for
operational planning.

## Problem Statement

Bike-sharing systems need to maintain an appropriate distribution of
bicycles across stations to meet customer demand. When more rides depart
from a station than return to it, the station may face a potential
shortage risk. Conversely, a station receiving more rides than depart
may experience a potential surplus.

This project explores: - Stations with high departure and return
activity. - Hourly and daily ride-demand patterns. - Differences between
member and casual riders. - Electric and classic bike usage. -
Station-level differences between departures and returns. - Weekday and
weekend ride behaviour. - Potential opportunities for bike
redistribution.

## Project Objectives

1.  Analyse overall Citi Bike ride performance.
2.  Identify frequently used departure and return stations.
3.  Understand hourly and daily ride-demand patterns.
4.  Compare member and casual customer behaviour.
5.  Analyse electric and classic bike usage.
6.  Calculate station-level net ride flow.
7.  Identify potential shortage and surplus locations.
8.  Provide operational insights to support redistribution planning.

## Dataset

-   **Source:** Citi Bike trip data
-   **Period analysed:** September 2026
-   **Selected records:** First 10,000 records
-   **Final records after cleaning:** 9,988

### Key Columns

  Column                     Description
  -------------------------- ----------------------------------
  `ride_id`                  Unique identifier for a ride
  `rideable_type`            Type of bicycle used
  `started_at`               Trip start date and time
  `ended_at`                 Trip end date and time
  `start_station_name`       Departure station name
  `start_station_id`         Departure station identifier
  `end_station_name`         Return station name
  `end_station_id`           Return station identifier
  `start_lat`, `start_lng`   Departure station coordinates
  `end_lat`, `end_lng`       Return station coordinates
  `member_casual`            Rider category: member or casual

## Tools & Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  **MySQL**                           Database storage and data handling

  **Microsoft Excel**                 Initial dataset inspection and
                                      validation

  **Power Query Editor**              Data cleaning and transformation

  **Power BI**                        Data modelling, visualisation, and
                                      interactive dashboards

  **DAX**                             Calculated columns and analytical
                                      measures
  -----------------------------------------------------------------------

## Data Cleaning & Preparation

Data preparation was carried out in Power Query Editor:

1.  Combined multiple data files into one dataset.
2.  Checked and corrected column data types.
3.  Converted trip start and end timestamps to Date/Time.
4.  Removed duplicate ride IDs.
5.  Inspected missing values in station-related columns.
6.  Created a `Trip_Duration` column.
7.  Filtered invalid negative trip durations and trips exceeding 24
    hours.
8.  Created `Trip_Date`, `Trip_Hour`, `Day_Name`, and `Month_Name`
    analytical columns.

The prepared dataset was loaded into Power BI for analysis and dashboard
development.

------------------------------------------------------------------------

## Dashboard Analysis & Insights

### 1. Business Performance Overview

**Subtitle:** September 2026 -- Ride Behaviour & Usage Analysis

**Purpose:** Understand overall ride performance and customer usage
behaviour.

**Key KPIs** - Total Rides - Average Trip Duration - Member Rides

**Visualisations** - Daily Ride Trends - Member vs Casual Customer
Distribution - Hourly Ride Demand by Customer Type - Bike Type slicer

**Key Insights** - Members account for approximately **76.04%** of total
rides. - Casual riders contribute approximately **23.96%** of rides,
indicating potential membership-conversion opportunities. - Average trip
duration is approximately **8.99 minutes**. - Daily ride demand
fluctuates throughout September. - Departure activity covers **105
distinct stations**.

**Business Value:** Provides an overview of service usage, customer
segments, and ride-demand behaviour.

### 2. Station Demand Analysis

**Subtitle:** Station-Level Activity & Mobility Patterns

**Purpose:** Identify high-demand stations and understand how ride
activity differs across locations.

**Key KPIs** - Total Departure Stations - Total Return Stations - Total
Rides

**Visualisations** - Top 5 Departure Stations by Customer Type - Top 5
Return Stations by Customer Type - Hourly Ride Demand by Customer Type -
Customer Type slicer

**Key Insights** - Identifies stations with the highest departure
activity. - Highlights stations receiving the highest number of
returning rides. - Member rides exceed casual rides across the selected
top stations. - Hourly analysis helps identify periods of increased ride
activity. - High-demand stations can be prioritised for operational
monitoring.

**Business Value:** Helps identify frequently used stations and
understand where operational attention may be required.

### 3. Rebalancing & Operational Optimization

**Subtitle:** Station Imbalance, Ride Demand & Redistribution Insights

**Purpose:** Identify potential station imbalances by comparing ride
departures and returns.

**Key Analysis** - Station Departure Rides - Station Return Rides -
Station Net Ride Flow - Top 5 Potential Shortage Stations - Top 5
Potential Surplus Stations - Weekday vs Weekend Ride Demand by Customer
Type

**Net Ride Flow Calculation**

``` text
Net Ride Flow = Return Rides - Departure Rides
```

  -----------------------------------------------------------------------
  Net Flow                            Interpretation
  ----------------------------------- -----------------------------------
  Negative                            More rides departed than returned;
                                      potential shortage risk

  Positive                            More rides returned than departed;
                                      potential surplus

  Zero                                Departure and return counts are
                                      equal
  -----------------------------------------------------------------------

**Key Insights** - Some stations record more departures than returns,
indicating potential bike shortage risks. - Stations with higher return
activity may require better redistribution planning. - Member and casual
customer demand differs between weekdays and weekends. - Station-level
ride flows can help prioritise locations for future redistribution
planning.

**Business Value:** Supports data-driven investigation of potential
station imbalances and redistribution opportunities.

## Business Recommendations

1.  Monitor stations with consistently high departure activity.
2.  Investigate stations with significantly negative net ride flow.
3.  Review stations with high return activity for possible bike
    accumulation.
4.  Plan redistribution activities around periods of high ride demand.
5.  Compare weekday and weekend demand before planning bike allocation.
6.  Consider customer usage patterns when planning bike availability.

## Project Limitations

This project uses trip-level records rather than historical station
inventory data. Therefore, departure and return counts can indicate
**potential station imbalances**, but they cannot confirm: - How long a
station remained empty or full. - Actual bicycle availability at a
particular time. - Station recovery time after a shortage. - Whether a
station was temporarily closed or reporting stale data.

Historical station-status snapshots, station capacity, and
bike-availability data would be required to measure these accurately.

## Project Outcome

The project demonstrates how raw bike-sharing trip data can be
transformed into useful operational insights through data cleaning,
database handling, analytical calculations, and interactive dashboards.

-   **Business Performance Overview:** Overall ride performance and
    customer behaviour.
-   **Station Demand Analysis:** High-activity stations and demand
    patterns.
-   **Rebalancing & Operational Optimization:** Potential station
    imbalances and redistribution opportunities.

The project demonstrates practical skills in data preparation, SQL,
Power BI, data visualisation, DAX calculations, and business-oriented
analytical thinking.

## Suggested Repository Structure

``` text
citi-bike-rebalancing-intelligence/
├── Dataset/
├── SQL/
├── PowerBI/
│   └── Citi_Bike_Dashboard.pbix
├── Documentation/
│   └── Project_Documentation.docx
├── Screenshots/
│   ├── dashboard_1.png
│   ├── dashboard_2.png
│   └── dashboard_3.png
└── README.md
```

Adjust folder and file names to match the files actually uploaded. Do
not upload confidential information or data you do not have permission
to share.

## Author

**\[Student Name\]**\
Student Code: `[Student Code]`\
Training Organization: `[Training Organization]`\
Course: `[Course Name]`
