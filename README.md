# AtliQ-Hospitality-Revenue-Booking-Analysis-Excel-PowerPivot-DAX
# AtliQ Hospitality Revenue & Booking Performance Analysis

An end-to-end hospitality analytics and financial reporting project built in **Microsoft Excel** using **Power Pivot** and **DAX**. This analysis evaluates property-level revenue, booking volume, customer ratings, and weekly OTA platform performance across AtliQ Hotels properties.

---

## Report Previews (Click Any Image to Open Full PDF)

### 1. All Properties Performance (June vs. July)
[![All Properties Performance Report](<All Properties Performance.jpg>)](<All Properties Performance.pdf>)

### 2. Booking Platforms By Week (AtliQ Grands)
[![Booking Platforms By Week Report](<Booking Platforms By Week.jpg>)](<Booking Platforms By Week.pdf>)

---

## Project Overview

Hospitality chains track revenue across multiple hotel tiers, booking channels, and seasonal periods. Using a relational Power Pivot data model built on `fact_bookings` and dimension tables (`properties`, `dates`, `rooms`), this project answers key operational questions:

- Which AtliQ hotel properties generate the highest revenue, booking volume, and average guest satisfaction ratings across June and July?
- How does booking channel performance (MakeMyTrip, Logtrip, Journey, Tripster, Direct Online/Offline) shift week over week for a flagship property like **AtliQ Grands**?
- Which platforms drive peak weekly revenue spikes?

---

## DAX Measures & KPIs

Custom **DAX** measures were built in Power Pivot to power dynamic PivotTable analysis with multi-level filters (`property_name`, `category`, `city`):

- **Total Bookings (`Total_Bookings`):** `COUNTROWS(fact_bookings)` (or `SUM` of booking transactions)
- **Total Revenue Generated (`Total_rev_generated`):** `SUM(fact_bookings[revenue_realized])`
- **Average Guest Rating (`Avg_rating`):** `AVERAGE(fact_bookings[ratings_given])`

---

## Key Business Insights

### All Properties Performance (June & July)
- **Overall Portfolio Performance:** Across all five hotel brands (`Atliq Blu`, `Atliq City`, `Atliq Exotica`, `Atliq Grands`, and `Atliq Seasons`), total bookings reached **765**, generating **₹1,09,72,075.00** in revenue with an overall average rating of **3.87**.
- **Top Revenue Generator:** **Atliq Exotica** led overall revenue in both months, generating **₹15,70,350.00** (98 bookings) in June and **₹17,11,425.00** (109 bookings) in July.
- **Highest Guest Satisfaction:** **Atliq Blu** achieved the highest customer rating in July at **4.58** (up from 4.40 in June, with bookings growing 55% from 85 to 132), whereas **Atliq Seasons** recorded the lowest ratings (2.30 in June; 2.50 in July).

### Booking Platforms By Week (`Atliq Grands` Filter)
- **Property Summary (W23, W24, W27, W28):** **Atliq Grands** recorded **93 total bookings** and **₹12,19,260.00** in revenue across the four tracked weeks.
- **Top OTA Performer:** Among named online travel agencies (OTAs), **MakeMyTrip** consistently outperformed competitors, peaking in **Week 27** as the single highest revenue-generating channel (**₹83,860.00** across 6 bookings, beating the "others" category) and reaching **₹95,900.00** (8 bookings) in **Week 28**.

---

## Repository Structure

```text
├── Report Using Power Pivot and DAX Measures.xlsx   # Excel workbook with Power Pivot Data Model, DAX measures & PivotTables
├── All Properties Performance.pdf                   # Exported PDF report: Property-wise monthly bookings, revenue & ratings
├── All Properties Performance.jpg                   # Preview image for All Properties Performance report
├── Booking Platforms By Week.pdf                    # Exported PDF report: Weekly OTA platform breakdown for AtliQ Grands
├── Booking Platforms By Week.jpg                    # Preview image for Booking Platforms By Week report
└── README.md                                        # Project documentation
