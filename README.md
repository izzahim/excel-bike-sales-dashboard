# Bike Sales Dashboard (Excel)

An interactive Excel dashboard exploring what kind of customer buys a bike, based on 1,000 customer records.

![Dashboard screenshot](dashboard.png)

## Questions

- Do buyers earn more than non-buyers?
- How does commute distance relate to buying a bike?
- Which age group buys the most?

## What I did

1. **Cleaned the data:** removed 26 duplicate rows (1,026 to 1,000) and replaced codes such as `M`/`S` and `M`/`F` with readable labels.
2. **Grouped ages** with a nested `IF` formula: Young Adult (under 31), Middle Age (31 to 53) and Old (54 and over).
3. **Summarised** the data with PivotTables.
4. **Built the dashboard** with PivotCharts and slicers for Marital Status, Region and Education.

## Key findings

- **48%** of customers bought a bike (481 of 1,000).
- **Middle-aged customers** bought at a higher rate (54%) than young adults (35%) and older customers (34%).
- **Commute distance matters:** only 30% of people commuting more than 10 miles bought, compared with 55% for 0-1 miles and 59% for 2-5 miles.
- **Buyers earned more on average** than non-buyers, for both women (55,774 vs 53,440) and men (60,124 vs 56,208).

These are patterns in this dataset and do not show that any one factor causes a purchase.

## How to use it

Download `Issa_Ibrahim_Bike_Sales_Dashboard.xlsx`, open it in desktop Excel, go to the **Dashboard** sheet and click the slicers to filter.

## Files

| Sheet | Contents |
|---|---|
| `bike_buyers` | Raw data |
| `Working Sheet` | Cleaned data |
| `Pivot Table` | PivotTables behind the charts |
| `Dashboard` | Charts and slicers |

## Data source

Practice dataset from Alex The Analyst's Excel project tutorial.
