# Bike Sales Dashboard (Excel)

An Excel dashboard that explores which customer characteristics are associated with buying a bike. Built with pivot tables, charts and slicers on a 1,000-customer dataset.

## Dataset
- Public "Bike Buyers" sample dataset, 1,000 customers after cleaning.
- Columns include income, marital status, gender, education, occupation, home ownership, number of cars, commute distance, region, age and whether the customer purchased a bike.
- I used it as a practice dataset to learn data cleaning and dashboard building.

## Data cleaning
- Removed 26 duplicate customer records (1,026 raw rows to 1,000 unique IDs).
- Converted the income column from text (e.g. `$40.000,00`) to numbers.
- Rebuilt the age group column with a formula (under 31, 31-54, 55+) after finding that the original groups did not match the ages.
- Fixed a corrupted column header and standardized sheet names.

## Method
- Pivot tables for purchase counts and rates by commute distance, age group, gender, region and education.
- Charts for the main comparisons.
- Slicers (gender, region, education) so the dashboard can be filtered interactively.

## Key findings
- Overall purchase rate: 48.1% (481 of 1,000 customers).
- Commute distance: customers living more than 10 miles away buy much less (29.7%) than those living closer (about 55-59% for the shortest and the 2-5 mile groups).
- Cars: customers with 0-1 cars buy more (about 57-61%) than those with 2+ cars (about 36%).
- Region: Pacific 58.9%, North America 43.3%.
- Marital status: singles 54.1%, married 42.9%.
- Income alone does not separate buyers well: the average income is 57,963 for buyers vs 54,875 for non-buyers.

These are associations in a small sample, not proof of cause and effect.


## Files
- `Bike_Sales_Dashboard.xlsx` – cleaned data, pivot tables and dashboard
- `dashboard.png` – screenshot of the dashboard

## Author
Hatice Kübra Barut
– Management Information Systems student, Eastern Mediterranean University
