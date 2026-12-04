# Customer Summary Dashboard

**Power BI · DAX · Power Query · report design · data storytelling**

![Overview page](images/overview.png)

## The brief

A client's marketing and customer teams kept sending one-off requests for the same answers: who are our customers, where are they, and how do they use the service? They needed one report they could filter themselves, and a plain read-out of what the numbers meant.

## What I built

A three-page Power BI report.

- **Overview:** a member count and six headline shares. Six filters sit along the top: searchable dropdowns, plus one-click plan buttons. Below them are charts for age, member type, state, top metro areas, devices, plan tier and sign-up channel. A line under the title always says how many members are in view and whether filters are on, and one button clears every filter.
- **Insights:** the story in one sentence, then three findings. Each finding shows the number, a plain-English explanation and the chart that proves it. The numbers and sentences are DAX measures, so they update when the data does.
- **How to use:** a guide for first-time users. It shows a map of the Overview page with numbered markers and five short steps.

![Insights page](images/insights.png)

## How it is built

- **Power Query:** loads the data through a folder parameter. It adds age groups, tenure bands and sort-order columns, then joins in location data.
- **DAX:** share-of-members measures, comparisons using `CALCULATE`, and text measures that write the subtitle and the insight sentences.
- **Design:** a custom dark theme. The page backgrounds are drawn in Python with Pillow, so every panel lines up exactly with the visual on top. Magenta marks the group worth noticing.
- **Power BI Project (`.pbip`):** every page, visual and measure is stored as plain text, so changes can be reviewed and version-controlled.

## What the data shows

- App use falls from 85% of members under 35 to 50% of members aged 55 and over.
- Premium and Ultra members are 2.6 times more likely to take the add-on than Basic and Standard members.
- Almost no one extends their plan in the first year, but 35% of longer-standing members do.

![How to use page](images/how-to-use.png)

## The result

Teams could answer their own questions in a few clicks instead of waiting on an analyst.
## About the data

I built this dashboard for a client. To protect customer privacy, it is recreated here with 25,000 rows of mock data and an anonymised business context: members of a US subscription service. No real customer appears.
