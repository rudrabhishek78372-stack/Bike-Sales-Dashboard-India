# 🏍️ Bike Sales Dashboard — India (FY2021–2025)

A two-page Power BI dashboard analyzing the Indian motorcycle market across 8 states and 6 major brands, built on a star-schema data model with custom DAX time intelligence and dynamic conditional formatting.

## 📊 Overview

| Page | Question it answers |
|---|---|
| **Executive Overview** | How is the business performing overall — revenue, growth, dealer efficiency, and which states/brands lead? |
| **Model & Offers Deep Dive** | Which bike models drive the most revenue, and are festival/seasonal discount campaigns actually moving the needle? |

## 🖼️ Dashboard Preview

### Executive Overview
![Executive Overview](screenshots/executive-overview.png)

### Model & Offers Deep Dive
![Model & Offers Deep Dive](screenshots/model-offers-deep-dive.png)

## 🔑 Key Insights

- **Royal Enfield leads brand revenue** at ₹96bn — roughly 1.8× its nearest competitor (Bajaj, ₹53bn)
- **Uttar Pradesh is the top-performing state** in total revenue
- **Festive Season drives ~20% of total revenue** (₹17bn of ₹83bn) despite covering a much smaller share of the calendar year
- **Only ~1.5% of revenue carries an active discount/offer tag** — "No Offer" sales account for ₹81.4bn vs. roughly ₹300-400M per individual campaign type, suggesting current promotional campaigns have limited reach relative to baseline demand
- **Meteor 350 is the top-selling individual model** (₹6.4bn), followed closely by Dominar 400 (₹6.2bn)
- **Year-over-year revenue growth is roughly flat** (-0.5%, latest complete year vs. prior year), despite stronger growth earlier in the 5-year window

## 🛠️ Tech Stack & Techniques

- **Power BI Desktop** — data modeling, DAX, report design
- **Star schema** with a dedicated `Date` dimension table (DAX `CALENDAR()`-based, marked as the official Date Table)
- **Time intelligence** — `TOTALYTD`, `SAMEPERIODLASTYEAR`, plus a custom "latest year vs. prior year" pattern that stays accurate regardless of which years are filtered
- **Dynamic conditional formatting** — DAX measures that return hex color codes (`Field Value` formatting) to auto-highlight the top-performing brand, state, and offer type — no manual color picking, updates automatically as data changes
- **Top N filtering** for the ranked bike model leaderboard
- **Custom sort-by-column** technique for correct chronological ordering of text-based date labels (e.g., "Jan 2021" sorting correctly before "Feb 2021")

See [`docs/dax-measures.md`](docs/dax-measures.md) for the full measure reference.

## 📁 Repository Structure

```
├── Bike_Sales_Dashboard.pbix
├── README.md
├── docs/
│   └── dax-measures.md
└── screenshots/
    ├── executive-overview.png
    └── model-offers-deep-dive.png
```

## 🚀 How to View

1. Download `Bike_Sales_Dashboard.pbix`
2. Open with [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (free)
3. No additional setup needed — data and model are embedded in the file

## 📄 Data

Sample motorcycle sales dataset for the Indian market (FY2021–2025), covering 8 states, 6 brands, and 24 individual bike models, with offer/festival/seasonal attributes for promotional analysis.

## 👤 Author

Abhishek
