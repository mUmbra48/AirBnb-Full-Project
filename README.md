# Seattle Airbnb Dashboard (Tableau)

An interactive Tableau dashboard that explores Airbnb listings in Seattle: how prices change with the number of bedrooms, which zip codes are most and least expensive, and how prices in the calendar data move through 2016.

**[View the live interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/abdulrahman.al.allawy/viz/AirBnbFullProject_17968188681900/Dashboard1)**

![Dashboard preview](dashboard.png)

## Questions the dashboard answers

- How does the average nightly price change with the number of bedrooms?
- How many listings are there for each bedroom count?
- Which Seattle zip codes have the highest and lowest average prices?
- How do prices in the calendar data change over the weeks of 2016?

## Key findings

- **Price rises steeply with size.** The average price goes from about $96 for 1 bedroom to about $585 for 6 bedrooms.
- **Most listings are small.** Of the 2,580 listings with 1 to 6 bedrooms, 1,811 are 1-bedroom, while only 5 have 6 bedrooms, so the larger-bedroom averages rest on very few listings.
- **Prices differ a lot by area.** Average price ranges from about $65 in zip code 98125 to about $207 in 98134.
- **Calendar prices trend upward.** The weekly total of calendar prices rises from roughly 1.0M at the start of 2016 to roughly 2.1M by the end of the year. This is the sum of listed nightly prices in the calendar data, not actual booking revenue.

## Visualizations

| View | Chart type | Fields used |
|------|-----------|-------------|
| Avg Price Per Bedroom | Bar chart | Bedrooms, average Price |
| Distinct Count of Bedroom Listings | Table | Bedrooms, distinct count of Id |
| Price by Zipcode (map) | Filled map | Zipcode, average Price |
| Price by Zipcode (bars) | Sorted bar chart | Zipcode, average Price |
| Revenue for Year | Line chart | Week of Date, price (Calendar) |

## Data

Airbnb Seattle data with two tables: **Listings** (one row per listing, with details such as bedrooms, zip code and price) and **Calendar** (the price for each listing by date).

Data source: add the link to the dataset you used here (for example Kaggle or Inside Airbnb).

## How it was built

1. Connected the Listings and Calendar tables in Tableau Public.
2. Set the Zipcode field's geographic role to ZIP Code so Tableau could draw the map.
3. Built each chart on its own sheet, then combined them on one dashboard with a consistent layout.
4. Published the dashboard to Tableau Public.

## Tools

- Tableau Public

## Credits

Built while following the Alex The Analyst "Full Beginner Project in Tableau" tutorial on YouTube, then adapted and extended.

## Author

Abdulrahman Al Allawy
