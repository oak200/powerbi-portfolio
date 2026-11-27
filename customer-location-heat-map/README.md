# Customer Location Heat Map

**Power BI · data modelling · DAX · maps**

![Page 1: customer map](images/mockup-1.png)

## The brief

A UK organisation that leases cars to disabled drivers wanted to see where its customers live and what they drive. The answers were sitting in raw customer records that nobody could easily explore.

## What I built

A two-page Power BI report.

- **Page 1, customer map:** a heat map of customers by postcode, so you can see at a glance where they are concentrated. Filters for country, region, fuel type and car make.
- **Page 2, customer overview:** how many customers there are, their average age, how many cars have been adapted for the driver (for example with hand controls or wheelchair access), and how many were part-paid by a grant. Every figure can be broken down by car make, fuel type and parliamentary constituency.

Behind the report sits a data model that links each customer to their postcode and constituency, with DAX measures for the headline figures and custom visuals for the heat map, filters and text search.

![Page 2: customer overview](images/mockup-2.png)

## The result

For the first time, the organisation could see its customer base area by area, down to each MP's constituency. A senior insight colleague called this level of detail invaluable.

## About the data

The real dashboard uses confidential customer data, so it is not published. The images are illustrative mock-ups of the layout, with no real data shown.
