# Restaurant Analytics | Power BI Case Study

## Executive Summary

This Power BI case study reviews marketplace revenue, restaurant pricing and ratings, delivery operations, and customer loyalty from **1 January 2024 to 31 October 2026**. The dashboard shows **145K orders**, **₹61M in revenue**, **4.2% revenue growth**, **₹424.4 AOV**, **7 orders per customer**, **3.92 average rating** (vs. **4.50 target**), **21.7% late deliveries** (**50.2% in High traffic**), and **19.8% loyal customers**.

Each section below summarizes insights and recommendations from that page's dashboard visuals.

## Business Question

Where should the marketplace focus growth, pricing and partner quality, and delivery and retention efforts to improve performance ?

## Tools and Report Structure

Built in **Power BI Desktop** using **Power Query**, **DAX measures**, and an Excel workbook (`Restaurant Analytics Dataset.xlsx`).

- **Revenue & Growth Overview** — marketplace KPIs, revenue by zone tier and order channel, acquisition-channel waterfall, and monthly revenue trend.

- **Cuisine, Rating & Pricing** — AOV and rating targets, cost-vs.-rating bubble chart, revenue by rating bucket, orders by cost bucket and segment, and top 8 restaurants.

- **Delivery & Customer Loyalty** — delivery SLA KPIs, traffic-level late share, order density matrix, acquisition-channel funnel, and loyalty by age group.

## Page 1 — Revenue & Growth Overview

### Insight: Marketplace scale and monthly revenue pattern

The overview shows **₹61M revenue** (**4.2% growth**), **145K orders** (**7 orders per customer**), **51K restaurants** (**₹1.19K per restaurant**), and **20K customers** (**₹3.13K per customer**). On the monthly chart, revenue peaks in **October (\~₹6.5M)** while **November (\~₹3.9M)** and **December (\~₹4.0M)** appear lower because 2026 data ends on 31 October (two years of Nov–Dec data vs. three years of Jan–Oct).

#### Recommendation

Track growth using **Total Orders**, **Total Revenue**, and **Orders Per Customer** together, and apply the **Year slicer** when reviewing monthly seasonality so November–December capacity is not under-planned.

### Insight: Suburban and Tech Corridor lead revenue, driven by Android App

**Tier 3 - Suburban** leads revenue (**₹15M Android, ₹7M iOS, ₹2M Web**), followed by **Tier 2 - Tech Corridor** (**₹13M Android, ₹6M iOS, ₹2M Web**) and **Tier 1 - Core** (**₹11M Android, ₹5M iOS, ₹2M Web**). **Android App** is the dominant channel across all zones, while **Web** remains flat at **₹2M** per tier.

#### Recommendation

Prioritize **Android App** experience and partner expansion in **Tier 3 - Suburban** and **Tier 2 - Tech Corridor**, while keeping **Web** as a secondary ordering channel.

### Insight: Organic and Referral drive most recorded channel revenue

The acquisition waterfall totals **₹60M** across **Organic (₹23M)**, **Referral (₹13M)**, **Instagram Ad (₹11M)**, **Google Ads (₹9M)**, and **Corporate Tie-up (₹4M)**. It filters out blank acquisition channels, so its total sits slightly below the **₹61M** KPI card.

#### Recommendation

Protect **Organic** and **Referral** momentum, test **Corporate Tie-up** for incremental volume, and use the **Total Revenue** card for report-wide totals.

## Page 2 — Cuisine, Rating & Pricing

### Insight: AOV beats target (+6.1%) while Average Rating trails target (-12.78%)

**Avg Order Value is ₹424.4** against a **₹400 goal (+6.1%)**, whereas **Avg Rating is 3.92** against a **4.50 goal (-12.78%)**. In the rating donut, **Good (47.52%)** and **Average (45.96%)** generate **93.48%** of revenue, while **Excellent (4.41%)** and **Low (2.11%)** remain small.

#### Recommendation

Focus restaurant-quality improvements on **Average-rated** high-revenue partners to lift the **3.92** rating toward **4.50** without eroding the **₹424.4** AOV.

### Insight: Service mix shifts from Delivery in Budget to Dine In in Premium

The treemap shows **Budget** is delivery-heavy (**32K Delivery vs. 24K Dine In**), **Mid Range** leans Delivery (**23K Delivery vs. 12K Dine In**), and **Premium** leans Dine In (**8K Dine In vs. 6K Delivery**). The bubble chart clusters most high-revenue restaurants between **₹400–₹800 cost for two** and **3.8–4.1 rating**.

#### Recommendation

Optimize **Budget** and **Mid Range** for Delivery efficiency, and protect the **Premium** Dine-In experience rather than relying on broad discounts.

### Insight: Top 8 restaurants span diverse cuisines with Beverages & Coffee leading

The top 8 leaders are **Cafe Coffee Day (₹177K, Beverages & Coffee)**, **Mainland China (₹136K, Chinese)**, **Toscano (₹133K, Italian)**, **Hammered (₹130K, North Indian)**, **Sherlock's Pub (₹123K, Continental)**, **Barbeque Nation (₹113K, North Indian)**, **The Hub - Ibis Hotel (₹108K, Finger Food)**, and **The Tao Terraces (₹103K, Thai)**.

#### Recommendation

Benchmark top-performing partners across these core cuisines and review their cost-versus-rating positions in the bubble chart before scaling promotions.

## Page 3 — Delivery & Customer Loyalty

### Insight: High traffic drives 67.9% of all late deliveries

Overall **Late Delivery % is 21.7% (31K late)**, **On-Time Delivery % is 78.3%**, and **Avg Delivery Time is 37.2 mins**. Within **High traffic (42K orders)**, **50.2% arrive late**, contributing **67.9% of all late deliveries** (vs. **27.4% Medium** and **4.8% Low**) consistently across all three Zone Tiers.

#### Recommendation

Concentrate rider staging and dynamic ETA planning on **High-traffic** periods across all Zone Tiers to cut the **50.2%** late rate and reduce overall late-order volume.

### Insight: Order density peaks at lunch, dinner, and Friday–Sunday

The Order Density matrix peaks during **11:00–14:00** and **20:00–23:00**, with **Friday, Saturday, and Sunday** consistently higher (\~5.8K–6.3K orders per peak slot) than **Monday–Thursday** (\~4.3K–4.7K).

#### Recommendation

Align restaurant readiness and rider shift coverage with **11:00–14:00** and **20:00–23:00**, especially **Friday through Sunday**, then track **Late Delivery %** and **Avg Delivery Time**.

### Insight: Younger cohorts and Organic/Referral lead customer volume

The report shows **19.8% Loyal Customers** (**₹5K Loyal Avg Spend**). By age, **25–34 (1.7K Loyal, 7.3K One-Time)** and **18–24 (1.0K Loyal, 4.0K One-Time)** hold the largest customer counts; by acquisition, the funnel shows **Organic (7K)**, **Referral (4K)**, **Instagram Ad (4K)**, **Google Ads (3K)**, and **Corporate Tie-up (1K)**, where percentages compare each channel to Organic (**19%** for Corporate Tie-up).

#### Recommendation

Target repeat-order offers at **25–34** and **18–24** customers, maintain **Organic** and **Referral** acquisition, and avoid reading funnel percentages as sequential drop-off rates.

## Management Priorities

1. **Reduce High-Traffic lateness (50.2%)** and align rider coverage with **11:00–14:00**, **20:00–23:00**, and **Fri–Sun** peaks.

2. **Close the rating gap (3.92 vs. 4.50)** by prioritizing **Average-rated (45.96% revenue)** partners while protecting **₹424.4 AOV**.

3. **Tailor channel strategy by tier**—**Android App** in **Tier 2/3**, **Delivery** for **Budget/Mid Range**, and **Dine In** for **Premium**.

4. **Grow repeat loyalty (19.8%)** among **18–34-year-olds** and use the **Year slicer** to evaluate true monthly trends.

## Metric Notes

- **Card Rounding**: **144.55K** orders displays as **145K**, **₹61.25M** as **₹61M**, **51.41K** restaurants as **51K**, **19.56K** customers as **20K**, and **7.39** orders/customer as **7**.

- **Monthly Chart Window**: Data spans **1 Jan 2024 – 31 Oct 2026**, so Nov–Dec aggregate two years while Jan–Oct aggregate three.

- **Waterfall Filter**: Page 1's Acquisition Channel waterfall excludes blank channels (\~₹1M), totaling **₹60M** vs. **₹61M** overall.

- **Loyalty & Funnel Definitions**: Loyal Customers are defined in DAX as `> 10` orders (**19.8%**); Page 3's funnel compares channel counts to Organic rather than sequential conversion stages.
