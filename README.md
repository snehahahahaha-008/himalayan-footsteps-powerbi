# Himalayan Footsteps Treks & Tours — Executive BI Dashboard

> **DISCLAIMER: FICTIONAL SIMULATED DATA**  
> **This is NOT a real organization, business, or operational dataset.**  
> Himalayan Footsteps Treks & Tours, its branch offices (Thamel and Lakeside), guides, customer profiles, and booking records are entirely fabricated and simulated strictly for practice, training, and portfolio demonstration purposes. None of the figures, identities, or events reflect real-world entities.

---

A comprehensive business intelligence dashboard engineered in Microsoft Power BI analyzing operational performance, customer trends, seasonality, and guide quality across a simulated 2024–2025 dataset.

---

## Executive Summary & Key Numbers (Simulated)
- **Total Bookings:** 3,240 groups (2,781 completed trips | 459 cancellations)
- **Total Revenue (Completed Only):** Rs. 817,394,000 (~Rs. 817.4M)
- **Trekkers Served:** 7,464 adventurers
- **Average Customer Rating:** 4.38 / 5.00 stars
- **Cancellation Rate:** 14.17%
- **2025 Target Performance:** Rs. 435.16M achieved against Rs. 440M target (98.9%)

---

## Architecture & Methods
- **Power Query ETL:** Handled multi-source Excel imports (`bookings_2024`, `bookings_2025`, and agency reference dimensions), removed duplicate and ghost records, sanitized currency strings to integers, standardized casing/spacing, and handled case-sensitive channel mappings.
- **Star Schema Modeling:** One-to-many (`1:*`) active relationships connecting dimension tables (`DateTable`, `Treks`, `Guides`, `Customers`, `Offices`) to central `Bookings` transactions.
- **DAX Calculations:** Measures built for completed-trip revenue, cancellation rates, per-trekker yield, and target pacing.
- **Chronological Date Engine:** DAX-generated calendar table linking `01 - Jan` through `12 - Dec` to prevent alphabetical sorting errors.

---

## Report Structure
1. **Owner Overview:** Multi-metric KPI cards, seasonal bookings comparison (2024 vs 2025), regional revenue distribution, 2025 revenue target gauge, and channel attribution.
2. **Treks & Seasons:** 100% stacked regional cancellation rates, cancellation drivers (weather vs. illness vs. permits), trek financial performance matrix with data bars, and monthly revenue pacing.
3. **Guide Performance:** Evaluation matrix with conditional formatting rules (`< 4.0` alert, `>= 4.5` excellence) and an AI Key Influencers visual.
4. **Customer Geography & Yield:** Global customer distribution map across 11 countries, per-trekker spend comparison, and an interactive AI Decomposition Tree.
5. **Interactive Architecture:**
   - Hidden **Guide Details** drill-through page with automatic context filtering.
   - Hidden custom **Trek Tooltip** card triggered on region hover.

---

## Top Findings (From the Practice Dataset)
1. **Everest Cancellation Vulnerability:** Everest routes face a **25.8% cancellation rate** (nearly double the company baseline of 14.17%), driven almost entirely by weather-related Lukla flight delays.
2. **Guide Quality Variance:** Suresh Karki averages **3.21 stars across 228 trips** (lowering group ratings by ~1.27 stars), whereas all other 17 agency guides maintain ratings of **4.40 to 4.55 stars**.
3. **High-Yield Markets:** German, Australian, and Dutch trekkers spend over **Rs. 156,000 per person** (~2.5x the per-person spend of domestic/Indian travelers).

---

## Repository Contents
- `Himalayan_Footsteps_Report.pbix` — Interactive Power BI Desktop project file.
- `Himalayan_Footsteps_Report.pdf` — High-resolution exported presentation deck.

---

*Academic / Portfolio Practice Project — All data, names, and organizations are completely fictitious.*
