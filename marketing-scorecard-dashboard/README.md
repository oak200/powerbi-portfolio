# Marketing Scorecard Dashboard

**Power BI · DAX · Power Query · KPI design · period comparisons · data storytelling**

![Scorecard page](images/scorecard.png)

## The brief

The owner of a growing online business and a small marketing team met once a month to review how things were going. The figures lived in different places: the online shop, the marketplaces, the ad platforms, the email tool and the review site. Every meeting started with someone pulling numbers together by hand. They wanted one report that showed how the month went at a glance, what changed and where to look next.

## What I built

A six-page Power BI report.

- **Scorecard:** twelve figures arranged in the order a customer meets the brand: **attract, convert, earn, keep**. Each tile shows the month's figure, the change as a green or red arrow, and what it was before. You pick a month and choose whether to compare with last month or the same month last year, which suits seasonal months like November. More ad spend is neither good nor bad, so its change is shown in grey. For return rate, lower is better, so a fall shows in green.
- **Customers:** new against returning customers by month, revenue by product range, a split by sales channel, the top UK regions and the best-selling products.
- **Sales:** revenue against the monthly target, by month, by product range and by sales channel.
- **Campaigns:** what each ad channel cost, the revenue it brought in, return on ad spend and cost per order.
- **Insights:** three findings, each with the number, a plain-English explanation and the chart behind it. The numbers and sentences are DAX measures, so they update when the data does.
- **How to use:** what each page answers, how to read the scorecard, definitions and tips.

![Customers page](images/customers.png)

![Campaigns page](images/campaigns.png)

## How it is built

- **Power Query:** loads seven tables from a folder parameter and builds a calendar table.
- **Data model:** a star schema. Orders, website visits, campaigns, subscribers, reviews and targets all link to one calendar, and orders and targets also link to one product-range table.
- **DAX:** a "report month" that falls back to the latest month when nothing is picked, and a switch between last month and the same month last year. Each of the 12 figures has a set of measures that work out its value, its earlier value, the change, an arrow-and-text label and a colour. The colours know which figures are better when they fall. The measures were generated from one definition list, so every figure behaves the same way.
- **Design:** a light theme built for this report. The page backgrounds are drawn in Python with Pillow from the same layout file that positions the visuals, so every panel lines up exactly.
- **Power BI Project (`.pbip`):** every page, visual and measure is stored as plain text, so changes can be reviewed and version-controlled.

![Sales page](images/sales.png)

## What the data shows

![Insights page](images/insights.png)

- **Email is the cheapest sale.** Email brings in about £30 for every £1 it costs, against about £3 for paid ads.
- **Repeat customers buy bigger baskets.** Returning customers spend 17% more per order than first-time buyers.
- **November makes the year.** With Black Friday, November brings in about twice the revenue of a normal month.

## The result

The monthly meeting starts from the same page every time. The team can see in a minute which figures moved and in which direction, then click through to the detail page that explains why.

![How to use page](images/how-to-use.png)

## About the data

I built this dashboard for a client. To protect the business, it is recreated here with mock data and an anonymised business context: an independent UK skincare brand that sells on its own website, on marketplaces and to wholesale stockists. The data covers about 50,000 orders from January 2024 to November 2026. No real customer or company figures appear.
