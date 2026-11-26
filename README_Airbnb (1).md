# Global Airbnb Performance Dashboard | Power BI

<p align="center">
  <img src="images/airbnb-dashboard-banner.png" alt="Global Airbnb Performance Dashboard banner" width="100%">
</p>

An interactive Power BI dashboard analysing Airbnb's global listing performance across 10 cities. The project explores historical listing trends, city-wise distribution, property-type pricing, customer ratings, review frequency, and host verification.

## Project Overview

The **Global Airbnb Performance Dashboard** provides a consolidated view of Airbnb marketplace performance. It is designed to help stakeholders explore how listings are distributed across cities and property types, how average prices differ by accommodation type, and what the available review and host-verification metrics reveal.

The dashboard contains four report pages, covering listing growth, city and property performance, customer reviews, and host trust.

## Dashboard Highlights

- **279,712** listings
- **10** cities
- **182,024** hosts
- **144** property types, as displayed in the dashboard
- **5,372.983K** reviews, as displayed in the dashboard

> These figures are reproduced from the dashboard's KPI cards. They should be interpreted according to the definitions and filters used in the underlying dataset.

## Business Questions

This analysis focuses on the following questions:

1. How have Airbnb listings changed over time?
2. Which property types account for the largest listing volumes?
3. Which cities have the highest listing counts?
4. How does average price vary across property types?
5. How do cities perform across customer rating categories?
6. How are reviews distributed by review frequency?
7. What proportion of hosts have verified identities and profile pictures?

## Dashboard Pages

### 1. Listing Growth and Trends

Examines the historical trend in total listings and compares listing volumes across entire places, private rooms, shared rooms, and hotel rooms. The timeline highlights the introduction, growth, peak, decline, reinvention, and COVID-19 periods.

### 2. City and Property Performance

Compares listing distribution across 10 cities, includes a cumulative percentage view, and compares average prices by property type. It also presents city-level ratings for accuracy, check-in, cleanliness, communication, and location.

### 3. Review Analysis

Explores review frequency and its cumulative percentage, alongside monthly review patterns for the cities shown in the dashboard.

### 4. Host Trust and Verification

Shows the distribution of hosts by identity-verification status and whether a profile picture is available.

## Key Business Insights

### Listing Growth and Market Trends

- Listing volumes increased substantially between 2011 and 2015, reaching their highest point around 2015 in the displayed trend.
- Entire-place listings form the largest property category, followed by private rooms.
- The chart shows a decline in listings after the peak, with a particularly sharp drop around the COVID-19 period.

### City-wise Listing Distribution

- Paris has the highest listing count among the cities shown, followed by New York and Sydney.
- The cumulative distribution indicates that the leading cities account for a substantial share of listings.

### Property Type and Pricing

- Hotel rooms have the highest displayed average price at approximately **$800**.
- Entire places average approximately **$673**.
- Shared rooms average approximately **$580**.
- Private rooms have the lowest displayed average price at approximately **$462**.

### Customer Ratings

- Ratings are generally high across accuracy, check-in, cleanliness, communication, and location.
- Mexico City records an accuracy rating of **9.70** and a cleanliness rating of **9.56** in the dashboard.

### Review Frequency

- The one-review category represents approximately **86.47%** in the review-frequency visual.
- The cumulative percentage reaches approximately **98.85%** by the third category.

### Host Trust and Verification

- **66.9%** of hosts are shown as identity verified with a profile picture.
- **32.6%** are shown as identity verified without a profile picture.
- **0.3%** are shown as not identity verified and without a profile picture.

## Business Recommendations

- Investigate the factors contributing to high listing volumes in leading cities such as Paris and New York.
- Explore the reasons for the decline in listing volumes after the historical peak.
- Compare pricing and listing mix across property types when evaluating market positioning.
- Monitor customer ratings across all five service-quality dimensions to identify areas that may need improvement.
- Encourage hosts to complete their profiles and verification where appropriate to strengthen trust signals.

## Tools and Technologies

- **Power BI Desktop** — dashboard development and data visualisation

## Notes and Limitations

- The insights in this README are based on the values and visuals visible in the supplied dashboard.
- The dashboard alone does not establish the causes of listing growth, decline, pricing differences, or customer-rating patterns. These should be treated as observed trends rather than proven explanations.
- The source dataset name, download link, exact data dictionary, and detailed data-cleaning steps were not included in the supplied dashboard. Add those details if they are available.

## Repository Structure

A suggested structure for this project repository:

```text
airbnb-performance-dashboard/
├── README.md
├── dashboard/
│   └── Airbnb_Performance_Dashboard.pbix
└── screenshots/
    ├── overview.png
    ├── city-and-property-performance.png
    ├── review-analysis.png
    └── host-trust.png
```

Update the filenames above to match the files you actually upload to the repository.

## Conclusion

This Power BI project brings together Airbnb listing trends, city-level performance, property pricing, customer ratings, review frequency, and host-verification metrics. It provides a high-level view of marketplace performance and highlights areas that could benefit from deeper business investigation.
