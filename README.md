# Hotel Performance Analytics

> Transforming raw operational noise into high-value executive intelligence.

---

## Repository Navigation & File Structure

Here are the official project files included in my repository:

* [Hotel Performance Analytics.pbix](./Hotel%20Performance%20Analytics.pbix) — The complete interactive Power BI dashboard application created by me.
* [Hotel Performance Analytics.xlsx](./Hotel%20Performance%20Analytics.xlsx) — The cleaned, processed, and validated dataset I used as my data foundation.
* [Hotel Performance Analytics-image .pdf](./Hotel%20Performance%20Analytics-image%20.pdf) — High-resolution PDF export of my three dashboard pages.
* [Hotel Performance Analytics-video.mp4](./Hotel%20Performance%20Analytics-video.mp4) — My full video walkthrough demonstrating my dashboard interactions and layout features.

---

## The Project Narrative

In the fast-paced hospitality industry, raw data often hides critical financial risks and operational inefficiencies. I designed Hotel Performance Analytics as an end-to-end analytics platform that navigates through massive booking logs, purges corrupt data entries, and delivers clean, actionable business metrics for decision-makers.

---

## Data Audit & Preprocessing Journey

Before building my visuals, I subjected the raw dataset to a rigorous data auditing and cleaning process in Microsoft Excel to ensure total statistical integrity:

1. Duplicate Elimination
   * Initial Record Count: 119,390 rows.
   * Duplicates Detected & Removed: 31,994 redundant duplicate entries.
   * Post-Deduplication Count: I reduced the dataset down to approximately 87,396 clean records, ensuring accurate KPI calculations without skewed counts.

2. Phantom Booking Cleanse
   * Logical Filtering: I filtered out records where Adults, Children, and Babies all equaled 0 simultaneously (phantom bookings with zero occupants).
   * Impact: I identified and removed approximately 170 to 180 invalid rows, keeping only true guest interactions.

3. Outlier Treatment
   * The Challenge: I discovered extreme, unrealistic spikes in financial metrics—most notably a single booking record displaying an ADR (Average Daily Rate) of $5,400, alongside extreme lead times exceeding 700+ days.
   * Strategic Handling: Rather than blindly dropping extreme ADR records, I applied statistical capping and context-driven filtering. I capped extreme outliers using percentile-based thresholds to prevent single-event noise from skewing my overall revenue averages and trendlines while retaining legitimate high-value stays.

---

## Dashboard Architecture

I split my solution into three highly tailored, executive-level dashboard views:

* Executive Overview: Revenue trends, total bookings ($22.9M+ Revenue), and my core KPIs.
* Operational Analysis: Cancellation rates (27.52%), deposit types, and room assignment shifts.
* Customer Demographics & Patterns: Stay behavior (weekdays vs weekends), origin mapping, and guest retention.

1. Executive Overview
My first page focuses on macro-level financial health. I tracked key metrics like Total Revenue ($22.9M), Total Bookings (87K), Average ADR ($106.46), and Cancellation Rate (27.52%), paired with time-series revenue growth and market segment breakdowns.

2. Operational Analysis
My second page delves into booking volatility and cancellation mitigation. I highlighted how Non-Refundable deposits drastically reduce cancellation rates and mapped overbooking gaps via my custom Room Assignment Matrix (Reserved vs Assigned Room Types).

3. Customer Demographics & Stay Patterns
My third page profiles guest habits to optimize hotel capacity. I analyzed weekday vs weekend stays, evaluated guest loyalty (96.14% New vs 3.86% Repeated Guests), and featured an interactive geographic map highlighting top guest origin countries.

---

## Tech Stack & Analytical Methods

* Microsoft Excel: I performed data auditing, deduplication, logical filtering, and outlier capping.
* Power BI Desktop: I designed the UI/UX dark-sidebar layout, custom theme styling, and interactive visuals.
* DAX (Data Analysis Expressions): I wrote custom measures for dynamic aggregations, cancellation rates, and occupancy averages.
* Data Modeling: I built a relational star-schema design backed by my dedicated date calendar dimension (Dim_Date).
