# 🚲 Smart City Bike Sharing -- Data Analysis Using Power BI

## Project Overview

This project analyses smart-city bike-sharing station data using
**Microsoft Power BI**. It explores station distribution, operational
status, bicycle availability, empty docking stands, station capacity and
geographical patterns.

The work covers data import, Power Query preparation, data modelling,
DAX measures, descriptive statistics and an interactive two-page Power
BI report.

### Main fields

  Field                     Description
  ------------------------- --------------------------------
  `number`                  Station number
  `name`                    Station name
  `address`                 Station address
  `position`                Latitude and longitude pair
  `banking`                 Banking availability indicator
  `bonus`                   Bonus station indicator
  `status`                  OPEN/CLOSED station status
  `Contract Name`           City or contract label
  `Bike Stands`             Total station capacity
  `Available Bike Stands`   Recorded empty stands
  `Available Bikes`         Recorded bicycles available
  `Last Update`             Last recorded update timestamp

## Project Objectives

1.  Import and profile the source dataset in Power BI.
2.  Clean and transform fields in Power Query.
3.  Split geographical coordinates into latitude and longitude.
4.  Create a composite station key using city/contract and station
    number.
5.  Organise the model into a fact table and supporting dimensions.
6.  Create DAX measures for station count, availability, capacity and
    descriptive statistics.
7.  Build interactive report pages with KPI cards, charts, a map and
    slicers.

## Data Preparation

The preparation workflow includes: - Checking source rows, columns,
blanks and duplicate records. - Assigning appropriate data types to
text, numeric, Boolean and timestamp fields. - Applying Trim and Clean
to text fields and standardising station status. - Splitting `position`
into `Latitude` and `Longitude`, then converting both to decimal
numbers. - Parsing `Last Update` and deriving a date-only field for date
analysis. - Creating `StationKey` from the cleaned city/contract and
station number. - Creating a capacity reconciliation flag:
`Bike Stands = Available Bike Stands + Available Bikes`. - Retaining
records that fail the reconciliation check and flagging them for review
rather than deleting them automatically.

## Data Model

The report uses a fact-and-dimension design: - `Fact_BikeSharing` --
station observations and numeric operational fields. - `Dim_City` --
city/contract labels. - `Dim_Station` -- station attributes and location
information. - `DimDate` -- calendar attributes such as date, year,
month, month number and quarter.

The intended relationship pattern is one-to-many from each dimension to
the fact table, using city/contract, `StationKey` and update date as
keys. 

## DAX Measures

The PBIX contains a Measures page with KPI cards for the following
measures:

-   `Total Stations`
-   `Total Bike Capacity`
-   `Total Available Bikes`
-   `Total Empty Stands`
-   `Average Bikes per Station`
-   `Bike Availability %`
-   `Empty Stand %`
-   `Capacity Issues`
-   `Open Stations`
-   `Closed Stations`
-   `City Rank`
-   `Station Rank`
-   `Average Station Capacity`
-   `Mean Available Bikes`
-   `Median Available Bikes`
-   `Std Dev Available Bikes`

These measures support overall KPIs, city and station comparisons,
availability ratios, capacity checks and descriptive statistics. Measure
values respond to report filters where the model relationships and
visual interactions permit.

## Power BI Report Pages

### 1. Measures

A dedicated page presents KPI cards for station count, bike capacity,
available bikes, empty stands, average availability, availability
percentages, capacity issues, open/closed stations, ranking measures and
descriptive statistics.

### 2. Dashboard

The dashboard page includes: - KPI cards for available bikes, total
stations and total bike capacity. - A card visual displaying operational
and capacity issue measures. - Year/month, station status, bike
availability status and city slicers. - A map using longitude and
latitude, with station status and available-bike information. - A bar
chart ranking stations by available bikes. - A scatter chart comparing
bike stands and available bikes by status. - A column chart comparing
station counts by city and status. - A bar chart comparing available
bikes and empty stands by city. - A donut chart showing OPEN versus
CLOSED station records.

## Key Dataset Findings

The following figures describe the supplied workbook.

  Indicator                                      Observed value
  -------------------------------------------- ----------------
  Station records                                         2,856
  City/contract labels                                       25
  OPEN records                                    2,650 (92.8%)
  CLOSED records                                     206 (7.2%)
  Sum of Bike Stands                                     57,203
  Sum of Available Bikes                                 19,646
  Sum of Available Bike Stands                           32,118
  Available bikes divided by listed capacity              34.3%
  Capacity reconciliation exceptions              1,283 (44.9%)

Lyon (448 records), Toulouse (431) and Bruxelles-Capitale (357) have the
largest record counts.

<img width="606" height="337" alt="image" src="https://github.com/user-attachments/assets/4d875863-f3d1-4bca-9ce5-ad0b6b1f0fa0" />




