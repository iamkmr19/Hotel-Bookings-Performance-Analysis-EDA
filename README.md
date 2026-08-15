# 🏨 Hotel Portfolio Performance — Cancellation & Revenue Analysis Dashboard

Interactive Power BI hotel-analytics dashboard analyzing **119,390 booking records** across a two-hotel portfolio (Hotel Jagat Inn & Hotel Ganges Park) in Haridwar, Uttarakhand, to generate actionable cancellation, revenue, and booking-channel insights.

> **Disclaimer:** This is an independent portfolio/business intelligence case study built on a hotel booking dataset. Hotel names and branding are used solely for presentation purposes.

## 📑 Table of Contents

- [📊 Project Overview](#-project-overview)
- [🎯 Business Problem](#-business-problem)
- [🎯 Project Objectives](#-project-objectives)
- [📁 Dataset](#-dataset)
  - [Dataset Columns](#dataset-columns)
  - [Property Coverage](#property-coverage)
- [📈 Key Dataset KPIs](#-key-dataset-kpis)
- [📊 Dashboard Design](#-dashboard-design)
  - [🏠 Home Page](#1--home-page)
  - [🏛️ Dashboard 1 — Hotel Jagat Inn At a Glance](#2--dashboard-1--hotel-jagat-inn-at-a-glance)
  - [📈 Dashboard 2 — Hotel Jagat Inn Performance Dashboard](#3--dashboard-2--hotel-jagat-inn-performance-dashboard)
  - [🏛️ Dashboard 3 — Hotel Ganges Park At a Glance](#4--dashboard-3--hotel-ganges-park-at-a-glance)
  - [📈 Dashboard 4 — Hotel Ganges Park Performance Dashboard](#5--dashboard-4--hotel-ganges-park-performance-dashboard)
- [🔍 Key Findings](#-key-findings)
- [💡 Strategic Recommendations](#-strategic-recommendations)
- [🛠️ Tools Used](#-tools-used)
- [🚀 Business Value](#-business-value)
- [🔄 Project Workflow](#-project-workflow)
- [📂 Repository Structure](#-repository-structure)
- [👨‍💻 Author](#-author)

---

## 📊 Project Overview

This project presents an interactive **Hotel Portfolio Performance Dashboard** developed to analyze booking cancellations, revenue trends, and channel performance for two properties — **Hotel Jagat Inn** (premium 3-star) and **Hotel Ganges Park** (budget 2-star), both located in Haridwar, Uttarakhand, India.

The project transforms **119,390 raw booking transaction records (2015–2017)** into an interactive business intelligence solution designed to help hotel management understand cancellation drivers, seasonal demand patterns (including the Kanwar Yatra pilgrimage surge), average daily rate (ADR) behavior, and booking-channel risk.

The dashboard provides both a **portfolio-level executive view** and **hotel-specific drill-down analysis** using interactive filters for:

* Month
* Year

The project combines **data cleaning, KPI development, cancellation-driver analysis, visualization, and business storytelling** to demonstrate an end-to-end data analytics workflow.

> **Disclaimer:** This is an independent portfolio/business intelligence case study built on a hotel booking dataset. Hotel names and branding are used solely for presentation purposes.

---

## 🎯 Business Problem

Both Hotel Jagat Inn and Hotel Ganges Park have struggled with elevated cancellation rates, resulting in diminished revenue streams and underutilized room capacity. Without an analytical dashboard, management may find it difficult to quickly answer questions such as:

* How many total bookings and cancellations does each property have?
* What is the Average Daily Rate (ADR), and how does it trend across the year?
* Which months drive the highest booking volume and revenue?
* Which booking channels contribute most to cancellations?
* How do the two hotels differ in cancellation behavior — and why?
* Where should management focus deposit policies, pricing strategy, and channel management efforts?

This project addresses these questions through an interactive Power BI dashboard and accompanying analytical report.

---

## 🎯 Project Objectives

The main objectives of the project were to:

1. Analyze overall booking performance (total bookings, ADR, cancellation %) per hotel.
2. Identify monthly and seasonal revenue trends for each property.
3. Analyze monthwise reservation status (cancelled vs. not cancelled).
4. Identify the booking channels driving the highest cancellation volume.
5. Compare cancellation behavior between a premium (3-star) and budget (2-star) property.
6. Analyze monthwise cancellation ADR to quantify revenue lost per cancellation.
7. Build interactive KPIs and visualizations.
8. Enable dynamic filtering by month and year.
9. Convert raw booking data into actionable, strategic business recommendations.

---

# 📁 Dataset

The dataset contains:

**119,390 transaction records**

covering booking details, cancellation status, guest stay information, rate data, and booking channel across two hotel properties.

### Dataset Columns

| Column | Description |
|---|---|
| hotel | Property name (Hotel Jagat Inn / Hotel Ganges Park) |
| is_canceled | Cancellation flag (1 = cancelled, 0 = not cancelled) |
| lead_time | Days between booking date and arrival date |
| arrival_date_year / month / week_number / day_of_month | Arrival date breakdown |
| stays_in_weekend_nights / stays_in_week_nights | Length of stay |
| adults / children / babies | Guest composition |
| meal | Meal plan booked |
| country | Guest's country of origin |
| market_segment | Market segment classification |
| distribution_channel | Booking channel (Online TA, Offline TA/TO, Direct, Corporate, Groups) |
| is_repeated_guest | Repeat guest flag |
| previous_cancellations / previous_bookings_not_canceled | Guest booking history |
| reserved_room_type / assigned_room_type | Room type details |
| deposit_type | Deposit policy applied to booking |
| customer_type | Customer type (Transient, Group, Contract, etc.) |
| adr | Average Daily Rate |
| total_of_special_requests | Number of special requests made |
| reservation_status | Final booking status (Check-Out, Canceled, No-Show) |
| reservation_status_date | Date of final status update |

### Property Coverage

| Property | Category | Location |
|---|---|---|
| Hotel Jagat Inn | Premium 3-Star | Bhoopatwala, Haridwar, Uttarakhand |
| Hotel Ganges Park | Budget 2-Star | Near Bhoopatwala, Haridwar, Uttarakhand |

---

# 📈 Key Dataset KPIs

Based directly on the uploaded dataset:

| KPI | Result |
|---|---:|
| Total Bookings (Portfolio) | 1,24,390 |
| Overall Cancellation Rate | 37% |
| Successful Stays | 62,411 |
| Hotel Jagat Inn — Total Bookings | 40,060 |
| Hotel Jagat Inn — Average ADR | ₹38,03,814 |
| Hotel Jagat Inn — Cancellation Rate | 27.76% |
| Hotel Ganges Park — Total Bookings | 79,330 |
| Hotel Ganges Park — Average ADR | ₹83,53,803 |
| Hotel Ganges Park — Cancellation Rate | 41.73% |

The gap between the two properties' cancellation rates (27.76% vs. 41.73%) highlights that budget-segment guests are significantly more prone to cancelling than premium-segment guests, despite Ganges Park generating nearly double the booking volume.

---

# 📊 Dashboard Design

The Power BI dashboard contains five pages.

## 1. 🏠 Home Page

![Home Page](images/Dashboard1.png)

The landing page introduces the **Hotel Portfolio Performance Overview** and provides navigation to:

* About Hotel Jagat Inn
* Hotel Jagat Inn KPI Dashboard
* About Hotel Ganges Park
* Hotel Ganges Park KPI Dashboard

The homepage highlights real-time performance tracking, revenue & occupancy insights, guest experience analysis, and operational efficiency monitoring across both properties.

---

## 2. 🏛️ Dashboard 1 — Hotel Jagat Inn At a Glance

![Hotel Jagat Inn At a Glance](images/Dashboard2.png)

Provides a property profile including location, amenities, and dashboard purpose for Hotel Jagat Inn, Haridwar — positioned as a premium 3-star property ideal for pilgrims, families, and business travelers.

---

## 3. 📈 Dashboard 2 — Hotel Jagat Inn Performance Dashboard

![Hotel Jagat Inn Performance Dashboard](images/Dashboard3.png)

### KPI Cards

* Total Bookings
* Average ADR (Average Daily Revenue)
* Cancellation %

### Visualizations

* Monthly Revenue Trend (line chart)
* Bookings by Channel (donut chart — Online TA, Direct, Corporate, Groups)
* Cancellation Trend by month (bar chart)
* Monthwise Performance table with Month/Year slicers

This page gives management a complete view of Jagat Inn's revenue stability and cancellation behavior.

---

## 4. 🏛️ Dashboard 3 — Hotel Ganges Park At a Glance

![Hotel Ganges Park At a Glance](images/Dashboard4.png)

Provides a property profile including location, amenities, and dashboard purpose for Hotel Ganges Park, Haridwar — positioned as a budget-friendly 2-star property close to Har Ki Pauri.

---

## 5. 📈 Dashboard 4 — Hotel Ganges Park Performance Dashboard

![Hotel Ganges Park Performance Dashboard](images/Dashboard5.png)

### KPI Cards

* Total Bookings
* Average ADR (Average Daily Revenue)
* Cancellation %

### Visualizations

* Monthly Revenue Trend (line chart)
* Bookings by Channel (donut chart — Online TA, Offline TA, Groups, Direct, Aviation)
* Cancellation Trend by month (bar chart)
* Monthwise Performance table with Month/Year slicers

This page is particularly useful for identifying Ganges Park's high-volume, high-cancellation-risk booking pattern.

---

# 🔍 Key Findings

### 1. Cancellation Summary
- **37% overall portfolio cancellation rate.**
- **Hotel Ganges Park** (budget, 2-star): ~72 cancellations per 100 successful stays — over **30,000 lost reservations**.
- **Hotel Jagat Inn** (premium, 3-star): ~38 cancellations per 100 successful stays — a much healthier, more predictable revenue stream.

### 2. Revenue Behavior
- **Hotel Jagat Inn** shows extreme ADR swings (₹40–₹220) driven by aggressive seasonal/dynamic pricing during peak events.
- **Hotel Ganges Park** maintains a steady ADR band (₹60–₹150) due to price-ceiling constraints typical of budget properties.

### 3. Seasonality — Kanwar Yatra Effect
- Both properties peak in **July–August**, driven by the **Kanwar Yatra**, one of India's largest annual religious pilgrimages, centered in Haridwar.
- **Hotel Ganges Park** suffers a **"winter inversion"** in December–February, where cancellations mathematically exceed retained stays.

### 4. Booking Channel Risk
- **Online Travel Agencies (OTAs)** are the dominant driver of cancellations at both properties — **56%** at Jagat Inn, **44%** at Ganges Park.
- Direct and corporate bookings are the most reliable channels, accounting for less than 10% of cancellations combined.

---

## 💡 Strategic Recommendations

**Hotel Jagat Inn — Protect Peak Earnings & Boost Winter Sales**
- Require non-refundable deposits for online bookings during peak summer months (July–August).
- Target corporate/business travelers in winter to offset low-season discounting.

**Hotel Ganges Park — Fix the Winter Booking Problem**
- Introduce "Pay Now, Save 15%" incentives to combat the winter cancellation collapse.
- Enforce deposit deadlines (14 days pre-arrival) for group and offline agent bookings.

**Strategy for Both Hotels**
- Incentivize direct bookings (free breakfast, early check-in, small discounts) to reduce OTA dependency and cancellation risk.
- Send automated pre-arrival messages (email/WhatsApp) to build guest commitment and reduce last-minute cancellations.

📄 Full methodology, charts, and detailed reasoning are available in the [Hotel Bookings Report](Report/Hotel%20Bookings%20Report.pdf).

---

# 🛠️ Tools Used

### Power BI

Used for:

* Dashboard development
* KPI cards
* Interactive Month/Year slicers
* Revenue trend and cancellation trend visualization
* Channel-wise donut charts
* Business intelligence reporting

### Python (Pandas, Matplotlib, Seaborn)

Used for:

* Data cleaning and preprocessing
* Exploratory data analysis (EDA)
* Cancellation summary, ADR trend, and channel-distribution charts feeding into the report

### Microsoft Excel

Used for:

* Source data storage (raw and total dataset)
* Data structuring prior to Power BI ingestion

### Data Analysis Concepts

The project demonstrates:

* Exploratory Data Analysis
* Data Cleaning & Transformation
* KPI Development
* Cancellation Driver Analysis
* Seasonal Trend Analysis
* Booking Channel Analysis
* Business Intelligence
* Data Visualization
* Business Storytelling

---

## 🚀 Business Value

This dashboard equips hotel management and stakeholders with the insights needed to make faster, data-driven decisions:

- **Reduce cancellations** by identifying which booking channels and months carry the highest risk
- **Optimize pricing strategy** through visibility into ADR elasticity across peak and off-peak seasons
- **Improve revenue predictability** by flagging Ganges Park's winter "cancellation inversion" for early intervention
- **Strengthen channel management** by shifting acquisition mix toward direct and corporate bookings
- **Support deposit policy design** with data-backed thresholds for high-risk months and channels
- **Guide capacity planning** around the Kanwar Yatra seasonal surge

---

# 🔄 Project Workflow

```text
Raw Hotel Booking Dataset (119,390 records)
        ↓
Data Cleaning & Profiling (Python)
        ↓
Data Quality Validation
        ↓
Exploratory Data Analysis (Cancellation, ADR, Channel Trends)
        ↓
KPI Development
        ↓
Power BI Dashboard (5 Pages)
        ↓
Interactive Drill-Down (Month/Year Filters)
        ↓
Business Insights
        ↓
Strategic Recommendations
```

---

# 📂 Repository Structure

```text
Project 3-Hotel-Bookings-Project/
│
├── dataset/
│   ├── hotel bookings dataset(total).xlsx
│   └── Hotel Bookings.xlsx
│
├── Python/
│   └── hotel_bookings.ipynb
│
├── Hotel Performance Dashboard.pbix
│
├── images/
│   ├── Dashboard1.png
│   ├── Dashboard2.png
│   ├── Dashboard3.png
│   ├── Dashboard4.png
│   └── Dashboard5.png
│
├── Report/
│   ├── Hotel Bookings Report.pdf
│   └── Hotel Bookings Report.docx
│
└── README.md
```

---

# 👨‍💻 Author

**Rishav Kumar Mishra**

Aspiring Data Analyst

📧 Email: iamkmr1999@gmail.com

🔗 GitHub: https://github.com/iamkmr19

💼 LinkedIn: https://www.linkedin.com/in/kmrishav19/

---

⭐ If you found this project useful, consider giving this repository a Star!