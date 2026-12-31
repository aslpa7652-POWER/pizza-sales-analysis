# Pizza Sales Analysis

**Business question:** When, what and how do customers buy, and how can we grow sales?

## Tools
Excel (Power Query, Pivot Tables, Slicers)

## Dashboard
![Pizza Excel Dashboard](Image/pizza_excel_dashboard.png)

## Project Files
| File | What it is |
|---|---|
| `Data/pizza_raw_data.csv` | Raw data (48,620 rows, 10 columns) |
| `Data/Pizza_Data_Clean.xlsx` | Cleaned data (Power Query) |
| `Excel/Pizza_Dashboard.xlsx` | Excel dashboard |

## Data Cleaning (Power Query)
- Converted order date from text to date
- Added columns: Day Name, Month Name, Hour, Size, Time of Day, Revenue (quantity × price)
- Removed "The " from pizza names
- No missing values or duplicates

## Key Insights
- Total revenue: **₹24.5M** from 21,350 orders; average order value **₹1,149**
- Afternoon and evening bring **86%** of revenue; peak hour is **12 PM**
- Wednesday is the best day; Friday is the weakest
- Large pizzas give **46%** of revenue; XXL gives only **0.1%**
- Top pizza: Thai Chicken; lowest: Brie Carre

## Recommendations
- Staff up for 12-2 PM and 5-7 PM
- Run a Friday offer
- Test morning and night deals
- Review the bottom 5 pizzas and the XXL size

## Limitations
- Data covers one year (2024), so patterns may not repeat.

## Author
[Aasif Iqbal](https://www.linkedin.com/in/aasif-iqbal-9a2725276)
