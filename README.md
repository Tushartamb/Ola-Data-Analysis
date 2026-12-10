# OLA Ride Booking Data Analysis

**Tools:** MySQL, Microsoft Power BI\
**Project type:** Data analysis and business intelligence

## Project Overview

This project analyzes OLA ride-booking data to understand ride demand,
booking performance, vehicle-category usage, revenue patterns,
cancellation behavior, and customer and driver feedback.

The objective is to turn booking-level transactional data into useful
business insights that can help monitor operations, improve the ride
experience, understand payment preferences, and support data-driven
decisions.

MySQL is used for data inspection and SQL-based business analysis.
Microsoft Power BI is used to build interactive dashboards and explore
the results visually.

## Dataset Overview

-   **Database:** `ola`
-   **Main table:** `bookings`
-   **Record grain:** One record per booking (to be validated using
    `Booking_ID`)
-   **Tools:** MySQL and Microsoft Power BI
-   **Columns supplied:** 19 fields

### Main data fields

  -----------------------------------------------------------------------
  Area                                Fields
  ----------------------------------- -----------------------------------
  Booking information                 `Date`, `Time`, `Booking_ID`,
                                      `Booking_Status`

  Customer and vehicle                `Customer_ID`, `Vehicle_Type`

  Trip details                        `Pickup_Location`, `Drop_Location`,
                                      `Ride_Distance`

  Operational metrics                 `V_TAT`, `C_TAT`,
                                      `Incomplete_Rides`,
                                      `Incomplete_Rides_Reason`

  Cancellation information            `cancelled_Rides_by_Customer`,
                                      `cancelled_Rides_by_Driver`

  Financial information               `Booking_Value`, `Payment_Method`

  Service feedback                    `Driver_Ratings`, `Customer_Ratin`
                                      / `Customer_Rating`
  -----------------------------------------------------------------------

> **Data note:** The supplied report mentions `Customer_Ratin` in the
> column list but uses `Customer_Rating` in the analysis query. Verify
> the exact column name in the database before running the query. Also
> verify the spelling of `cancelled_Rides_by_Driver`.

The source report does not specify the dataset's exact row count or
missing-value count. These should be measured during data-quality
validation rather than assumed.

## Tools and Technologies

-   **MySQL:** Database setup, data inspection, filtering, aggregation,
    and business-question analysis.
-   **Microsoft Power BI:** Data preparation, interactive dashboards,
    KPI reporting, and visual analysis.

## Database Setup

Create and select the project database:

``` sql
CREATE DATABASE ola;
USE ola;
```

The main analysis table is named `bookings`. Load the source dataset
into this table before running the queries below.

## Data Understanding and Preparation

Before analysis, review the table structure, column names, data types,
and data quality.

Recommended validation checks:

1.  Inspect the table structure and verify each column's data type.
2.  Check whether `Booking_ID` is unique and whether each row represents
    one booking.
3.  Identify missing or `NULL` values in important fields such as
    `Booking_ID`, `Date`, `Booking_Status`, `Booking_Value`,
    `Ride_Distance`, and ratings.
4.  Review category consistency in `Booking_Status`, `Vehicle_Type`, and
    `Payment_Method`.
5.  Validate numeric fields such as `Booking_Value`, `Ride_Distance`,
    `V_TAT`, `C_TAT`, `Driver_Ratings`, and `Customer_Rating`.
6.  Check the distinct booking-status and cancellation-reason values
    before applying SQL filters.
7.  Confirm the exact physical column names, especially `Customer_Ratin`
    / `Customer_Rating` and `cancelled_Rides_by_Driver`.

## SQL Analysis: Business Questions

The project uses SQL to investigate ten business questions.

### 1. Retrieve all successful bookings

``` sql
SELECT *
FROM bookings
WHERE Booking_Status = 'Success';
```

Returns bookings marked as successful and provides a base for examining
completed rides.

### 2. Average ride distance for each vehicle type

``` sql
SELECT
    Vehicle_Type,
    AVG(Ride_Distance) AS avg_distance
FROM bookings
GROUP BY Vehicle_Type;
```

Compares typical ride distances across vehicle categories.

### 3. Total rides cancelled by customers

``` sql
SELECT COUNT(*) AS customer_cancelled_rides
FROM bookings
WHERE Booking_Status = 'Cancelled by Customer';
```

Counts bookings cancelled by customers. Confirm that the status text
matches the values in the database.

### 4. Top 5 customers by number of rides

``` sql
SELECT
    Customer_ID,
    COUNT(Booking_ID) AS total_rides
FROM bookings
GROUP BY Customer_ID
ORDER BY total_rides DESC
LIMIT 5;
```

Ranks customers by booking frequency, not by total spending.

### 5. Driver cancellations due to personal and car-related issues

``` sql
SELECT COUNT(*) AS driver_cancellations
FROM bookings
WHERE cancelled_Rides_by_Driver =
    'Personal & Car related issue';
```

Counts driver cancellations associated with the specified reason.
Confirm that the column contains reason text and that the spelling and
value match the database.

### 6. Maximum and minimum driver ratings for Prime Sedan

``` sql
SELECT
    MAX(Driver_Ratings) AS max_rating,
    MIN(Driver_Ratings) AS min_rating
FROM bookings
WHERE Vehicle_Type = 'Prime Sedan';
```

Finds the highest and lowest driver ratings for Prime Sedan bookings.

### 7. Retrieve all rides paid using UPI

``` sql
SELECT *
FROM bookings
WHERE Payment_Method = 'UPI';
```

Returns bookings where the payment method is UPI.

### 8. Average customer rating by vehicle type

``` sql
SELECT
    Vehicle_Type,
    AVG(Customer_Rating) AS avg_customer_rating
FROM bookings
GROUP BY Vehicle_Type;
```

Compares average customer feedback across vehicle categories. Adjust the
column name if the actual schema uses `Customer_Ratin`.

### 9. Total booking value of successful rides

``` sql
SELECT
    SUM(Booking_Value) AS total_successful_ride_value
FROM bookings
WHERE Booking_Status = 'Success';
```

Calculates the total booking value for successful bookings. This is a
useful revenue measure if successful bookings represent completed and
chargeable rides.

### 10. Incomplete rides with their reasons

``` sql
SELECT
    Booking_ID,
    Incomplete_Rides_Reason
FROM bookings
WHERE Incomplete_Rides = 'Yes';
```

Lists the booking identifier and reason for rides marked as incomplete.

## Power BI Dashboard

The Power BI report is organized into five dashboard views:

  -----------------------------------------------------------------------
  Dashboard page                      Main visuals and analysis
  ----------------------------------- -----------------------------------
  **Overall**                         Ride Volume Over Time; Booking
                                      Status Breakdown

  **Vehicle Type**                    Top 5 Vehicle Types by Ride
                                      Distance; Average Customer Ratings
                                      by Vehicle Type

  **Revenue**                         Revenue by Payment Method; Top 5
                                      Customers by Total Booking Value;
                                      Ride Distance Distribution Per Day

  **Cancellation**                    Customer Cancellation Reasons;
                                      Driver Cancellation Reasons

  **Ratings**                         Driver Ratings Distribution;
                                      Customer Ratings Distribution;
                                      Customer vs. Driver Ratings
  -----------------------------------------------------------------------

### Visual descriptions

1.  **Ride Volume Over Time:** A line or column chart showing booking
    count by date. The date axis can be explored by day, week, or month.
2.  **Booking Status Breakdown:** A pie or doughnut chart showing
    booking counts or percentages by status.
3.  **Top 5 Vehicle Types by Ride Distance:** A bar chart ranking
    vehicle categories by total ride distance, with a Top N filter.
4.  **Average Customer Ratings by Vehicle Type:** A column chart
    comparing average customer ratings across vehicle categories.
5.  **Cancelled Rides Reasons:** Separate charts for customer and driver
    cancellation reasons.
6.  **Revenue by Payment Method:** A chart showing total booking value
    for each payment method, such as Cash, UPI, or card. Define
    consistently whether only successful rides are included.
7.  **Top 5 Customers by Total Booking Value:** A leaderboard ranking
    customers by the sum of `Booking_Value`. This is different from
    ranking customers by ride count.
8.  **Ride Distance Distribution Per Day:** A date-based visual showing
    ride-distance patterns. Clearly state whether the visual shows
    individual rides, daily totals, or daily averages.
9.  **Driver Ratings Distribution:** A histogram or box plot showing the
    spread of driver ratings. A custom Power BI visual may be needed for
    a box plot.
10. **Customer vs. Driver Ratings:** A scatter plot comparing both
    ratings for each completed ride. `Booking_ID` can be included in the
    tooltip.

### Dashboard screenshots

The project report includes dashboard screenshots showing the five
report sections:

-   **Page 8:** Vehicle Type and Overall dashboard views.
-   **Page 9:** Revenue and Cancellation dashboard views.
-   **Page 10:** Ratings dashboard view.

The screenshots show an example reporting period of **1 July 2024 to 30
July 2024**. The Overall view displays approximately **20.41K total
bookings** and **12.65K successful rides**. The Cancellation view
displays approximately **5.74K cancelled bookings** and a **28.10%
cancellation rate**. These are figures displayed in the report
screenshots; refresh and validate them against the source dataset before
using them as final business results.

## Business Insights and Expected Outcomes

The dashboard is designed to help business users investigate:

-   **Demand trends:** Identify dates or periods with higher and lower
    ride volumes.
-   **Booking performance:** Understand successful bookings and
    different cancellation outcomes.
-   **Vehicle utilization:** Identify vehicle types contributing the
    greatest total ride distance.
-   **Customer experience:** Compare average customer ratings across
    vehicle categories.
-   **Cancellation management:** Identify frequent customer and driver
    cancellation reasons.
-   **Revenue mix:** Understand booking value by payment method and
    identify high-value customers.
-   **Trip patterns:** Review daily ride-distance variation and the
    overall spread of trip distances.
-   **Service quality:** Compare driver and customer rating
    distributions and look for relationships between them.

Actual findings and numeric conclusions should be added after refreshing
Power BI with the source dataset.

## Important Points to Verify

Before final submission or publication:

-   Add the actual dataset row count and missing-value count after
    checking the source data.
-   Confirm the exact status labels in `Booking_Status`.
-   Confirm the physical column names for `Customer_Rating` /
    `Customer_Ratin` and `cancelled_Rides_by_Driver`.
-   Keep the two customer analyses distinct: the SQL query ranks by ride
    count, while the Power BI visual ranks by total booking value.
-   Decide whether revenue calculations should include only successful
    bookings.
-   Confirm which fields contain cancellation-reason text and which
    fields are flags.
-   Validate the dashboard figures against the refreshed source data.

## Conclusion

The OLA Ride Booking Data Analysis project combines SQL-based business
analysis with Power BI visualization. MySQL is used to retrieve and
aggregate booking data for questions related to successful rides,
vehicle distance, cancellations, ratings, payment methods, booking
value, and incomplete rides. Power BI organizes the analysis into an
interactive report covering overall performance, vehicle type, revenue,
cancellations, and ratings.

Together, these tools provide a structured view of ride operations and
help convert transactional records into business information that can
support data-driven decisions.
