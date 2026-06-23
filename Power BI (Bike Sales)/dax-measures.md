# DAX Measures Reference

Technical documentation of every measure and calculated column built into the data model, grouped by table.

## Date Table

A calculated table built with `CALENDAR(DATE(2021,1,1), DATE(2025,12,31))`, marked as the official Date Table to enable time-intelligence functions.

| Column | Type | Purpose |
|---|---|---|
| `Year`, `Quarter`, `QuarterName` | Calculated | Year/quarter grouping |
| `MonthNumber`, `MonthName`, `MonthShort` | Calculated | Month grouping, correctly sorted |
| `Day`, `DayOfWeekNumber`, `DayName` | Calculated | Day-level detail |
| `YearMonth`, `YearQuarter` | Calculated | Combined period labels for axis display |
| `YearMonthNumber` (hidden) | Calculated | `'Date'[Year]*100 + 'Date'[MonthNumber]` — numeric sort key behind `YearMonth`, ensures "Jan 2021" sorts before "Feb 2021" instead of alphabetically |
| `IsWeekend` | Calculated | Weekend flag |

## Bike Sales Table

| Measure | DAX | Purpose |
|---|---|---|
| Total Units Sold | `SUM('Bike Sales'[Units_Sold])` | Core volume total |
| Total Revenue | `SUM('Bike Sales'[Revenue_INR])` | Core revenue total |
| Total Profit | `SUM('Bike Sales'[Profit_INR])` | Core profit total |
| Profit Margin % | `DIVIDE([Total Profit], [Total Revenue])` | Profitability ratio |
| Total Dealers | `SUM('Bike Sales'[Dealers])` | Dealer network size |
| Avg Revenue per Dealer | `DIVIDE([Total Revenue], [Total Dealers])` | Dealer efficiency |
| Revenue PY | `CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))` | Prior-year revenue for the current period context |
| Revenue YoY % | `DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY])` | Period-over-period growth — accurate when used in a single-period context (e.g. one point on a monthly trend line) |
| **Revenue YoY % (Latest Year)** | See below | Robust headline YoY metric — accurate regardless of how many years are selected |
| Revenue YTD | `TOTALYTD([Total Revenue], 'Date'[Date])` | Year-to-date running total |
| Units Sold PY / Units YoY % | Same pattern as revenue, applied to units | Volume growth tracking |
| Top Brand Highlight Color | See below | Dynamic highlight for the top-revenue brand |
| Top State Highlight Color | Same pattern, by State | Dynamic highlight for the top-revenue state |

### Revenue YoY % (Latest Year) — the robust version

```dax
Revenue YoY % (Latest Year) =
VAR LatestYear = CALCULATE(MAX('Date'[Year]), ALLSELECTED('Date'))
VAR CurrentYearRevenue = CALCULATE([Total Revenue], 'Date'[Year] = LatestYear)
VAR PriorYearRevenue = CALCULATE([Total Revenue], 'Date'[Year] = LatestYear - 1)
RETURN DIVIDE(CurrentYearRevenue - PriorYearRevenue, PriorYearRevenue)
```

**Why this exists:** the simple `Revenue YoY %` measure (using `SAMEPERIODLASTYEAR`) only computes a meaningful number when exactly one period is in filter context. On a KPI card with no slicer selection — sitting across the *entire* multi-year range by default — `SAMEPERIODLASTYEAR` ends up comparing one year's revenue against the cumulative sum of all the others, producing a misleading percentage. This version always anchors to "the latest year currently in context vs. the year before it," so it stays correct whether one year or all years are selected.

### Dynamic highlight pattern (used for Brand, State, and Offer Type)

```dax
Top Brand Highlight Color =
VAR CurrentRevenue = [Total Revenue]
VAR MaxRevenue =
    CALCULATE(
        MAXX(
            ALLSELECTED('Bike Sales'[Brand]),
            CALCULATE([Total Revenue])
        )
    )
RETURN IF(CurrentRevenue = MaxRevenue, "#118DFF", "#D1D1D1")
```

Returns a hex color string per category, applied to a chart's color property via Power BI's **"Field value"** formatting style (not "Rules" — Rules can't express rank-based comparisons). The bar matching the current maximum lights up automatically; everything else stays gray. No manual color picking, and it updates live as filters change.

## Sales with Model Table

| Measure | DAX | Purpose |
|---|---|---|
| Total Units/Revenue/Profit Sold (Model) | `SUM(...)` | Core totals at model-level |
| Profit Margin % (Model) | `DIVIDE([Total Profit (Model)], [Total Revenue (Model)])` | Profitability ratio |
| Avg Discount % | `AVERAGE('Sales with Model'[Offer_Discount_Pct])` | Average promotional discount |
| Festive Season Revenue | `CALCULATE([Total Revenue (Model)], 'Sales with Model'[Season] = "Festive Season")` | Revenue during festive periods |
| Festive Season Revenue % | `DIVIDE([Festive Season Revenue], [Total Revenue (Model)])` | Festive contribution share |
| Discounted Revenue | `CALCULATE([Total Revenue (Model)], 'Sales with Model'[Offer_Type] <> "No Offer")` | Revenue tied to an active offer |
| Discounted Revenue % | `DIVIDE([Discounted Revenue], [Total Revenue (Model)])` | Promo penetration — found to be ~1.5% |
| Revenue (Model) PY / YoY % | Same `SAMEPERIODLASTYEAR` pattern as Bike Sales | Year-over-year tracking |
| Distinct Bike Models | `DISTINCTCOUNT('Sales with Model'[Bike_Model])` | Model catalog size (24) |
| Top Offer Type Highlight Color | Same dynamic highlight pattern, by Offer Type | Auto-highlights the dominant offer type ("No Offer") |

## Relationships

- `Bike Sales[Date]` → `Date[Date]` (Many-to-One, single direction)
- `Sales with Model[Date]` → `Date[Date]` (Many-to-One, single direction)

Power BI's auto-generated "Local Date Tables" (created by the Auto Date/Time feature) were deactivated on both fact tables in favor of the single shared `Date` dimension — standard practice to avoid two competing date paths in the model.
