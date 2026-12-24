# Global Superstore report in Power BI

An interactive sales report on 51,290 order lines from 165 countries, 2012 to 2015.

![Product page](images/products.webp)

![Region page](images/regions.webp)

*Pictures redrawn from the Power BI file for the web, with 2015 selected.*

## What it shows

- **Sales grew 26% in 2015**, from $3.41M to $4.30M. Profit grew 24%, to $504K.
- **Tables lose money.** They are the only one of 17 sub-categories with a loss: $31K in 2015, on $243K of sales.
- **Copiers make the most profit**, $104K in 2015, although phones sell slightly more.
- **Western Europe is the largest region**, with $603K of sales in 2015.

## Pages

| Page | What it answers |
|---|---|
| Product | Which categories and products sell, and which make money |
| Customer | Who the top customers are, and how each segment changes over time |
| Region | Where sales and profit come from |
| Drillthrough | Profit by year, quarter, month and day for one category |
| Tooltip | The orders behind a region, shown when you point at it |

The report uses DAX measures for comparing with the year before, running totals and quarter-to-date sales. It also uses four custom visuals: tornado, sunburst, sankey and bar chart race.

## Open it

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows).
2. Open `GlobalSuperStore.pbix`. The data is inside the file.
3. Pick one year first. The change from the year before only makes sense for a single year.

## Data

Global Superstore, a public sample dataset used for practising data analysis. Its customers and orders are not real.
