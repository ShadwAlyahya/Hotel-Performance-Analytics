# Hotel Performance Analytics

> Transforming hotel booking data into actionable business insights through data cleaning, analysis, and interactive visualization.

## Project Overview

Hotel Performance Analytics is a data analysis project focused on exploring hotel booking patterns, evaluating operational performance, and understanding customer behavior.

Using the Hotel Booking Demand dataset, the project applies data preparation and analysis techniques in Microsoft Excel, followed by interactive dashboard development in Power BI.

The analysis is organized into three perspectives:

- **Executive Overview:** Key performance indicators and booking trends.
- **Operational Analysis:** Booking cancellations, deposit types, and operational patterns.
- **Customer Demographics & Patterns:** Guest characteristics, geographical distribution, and stay behavior.

## Dataset

The project uses the [Hotel Booking Demand dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand), which contains hotel booking records for a city hotel and a resort hotel.

| Dataset | Records |
|---|---:|
| Original dataset | 119,390 |
| Processed dataset | 87,228 |

## Data Preparation

Data preparation was performed in Microsoft Excel to create a structured dataset for analysis.

The verified preparation steps include:

- **Duplicate Removal:** Identified and removed 31,994 exact duplicate records.
- **Invalid Guest Records:** Excluded records where the number of adults, children, and babies was zero.
- **Calculated Columns:** Created additional analytical fields to support the dashboard.

### Derived Fields

| Field | Calculation |
|---|---|
| Total Stay Nights | Weekend Nights + Weekday Nights |
| Total Guests | Adults + Children + Babies |
| Total Revenue | ADR × Total Stay Nights |

The processed dataset contains 87,228 records and 36 columns.

## Dashboard & Analysis

The Power BI dashboard consists of three interactive pages, each focusing on a different aspect of hotel performance.

### 1. Executive Overview

Provides a high-level view of hotel performance through key metrics and booking trends, including revenue, booking volume, ADR, and cancellation patterns.

![Executive Overview](images/executive-overview.png)

### 2. Operational Analysis

Explores operational indicators, including cancellation patterns, deposit types, room-related metrics, and booking distribution across market segments.

![Operational Analysis](images/operational-analysis.png)

### 3. Customer Demographics & Stay Patterns

Examines guest characteristics, geographical distribution, customer types, and stay behavior.

![Customer Demographics & Stay Patterns](images/customer-demographics.png)

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Bookings | 87,228 |
| Total Revenue (Non-Canceled Bookings) | 22,967,611.95 |
| Average ADR | 106.46 |
| Cancellation Rate | 27.52% |
| Canceled Bookings | 24,008 |

*Revenue excludes canceled bookings. Monetary values are presented in the dataset's original units.*

## Tools & Technologies

- **Microsoft Excel:** Data preparation, cleaning, and calculated columns.
- **Power BI:** Interactive dashboard development and data visualization.
- **DAX:** Measures and analytical calculations.
- **Data Analysis:** KPI development, trend analysis, and operational insights.

## Repository Contents

- `Hotel Performance Analytics.pbix` — Interactive Power BI dashboard.
- `Hotel Performance Analytics.xlsx` — Processed dataset and supporting analysis.
- `Hotel Performance Analytics-video.mp4` — Dashboard walkthrough.
- `images/` — Dashboard screenshots used in this README:
  - `executive-overview.png`
  - `operational-analysis.png`
  - `customer-demographics.png`

## Project Objective

The objective of this project is to demonstrate how raw hotel booking data can be transformed into structured information and interactive visual insights that support the evaluation of business performance and operational patterns.
