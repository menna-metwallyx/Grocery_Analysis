# Grocery Store Analysis with K-Means and Apriori in R

Data analysis of a grocery store's sales transactions in R: customer spending by age, city, gender and payment method, customer segmentation with **K-Means**, and market basket analysis with the **Apriori** algorithm to find items that are often bought together.

The project follows the six phases of data analysis: **Ask → Prepare → Process → Analyze → Share → Act**.

## Business questions

1. **Demand:** which items sell, and how much, so stock can be forecast and shortages or overstock avoided.
2. **Buying patterns:** which items are bought together, to guide shelf placement and promotions.
3. **Customer potential:** spending by age group, city, payment mode, customer and gender, to build targeted marketing plans.

## Inputs

| Input | Range |
|---|---|
| Dataset path (`grc.csv`) | |
| Number of clusters for K-Means | 2 to 4 |
| Minimum support and minimum confidence for Apriori | 0.001 to 1 |

All user inputs are validated before running.

## Tools

- **readr**: read the CSV
- **dplyr**: group and summarise data
- **arules**: Apriori association rules
- **Base R graphics**: charts and dashboard
- Excel (PivotTables, sort and filter) for a first look at the data

## Data cleaning

- Dropped the meaningless `rnd` column.
- Fixed two duplicated items, **"cream cheese"** and **"roll products"**, caused by a trailing space in data entry: 366 rows had the extra space and 24 did not. The two versions were merged into one item with the combined count.

## Visualizations

### Dashboard: payment methods, spending by age, spending by city, spending distribution
![Dashboard](images/dashboard.png)

- Cash spending is slightly higher than credit spending.
- Ages **22, 37 and 55** spend the most.
- **Alexandria, Cairo and Hurghada** are the top-spending cities.
- Total spending ranges from **100 to 2,500**, with a median of about **1,250**.

### Total spending by customer and customer count by gender
![Spending by customer and count by gender](images/spending_by_customer_and_gender_count.png)

- The top 3 customers by spending are **Mohamed, Magdy and Walaa**.
- There are slightly more male customers than female customers.

### Total spending by gender
![Spending by gender](images/spending_by_gender.png)

- Male customers spend more in total than female customers.

### Most selling items
![Most selling items](images/most_selling_items.png)

- Top 3 items: **whole milk, other vegetables, rolls/buns**
- Bottom 3 items: **baby food, sound storage medium, preservation products**

## K-Means clustering (customers by age and total spending)

![K-Means output](images/kmeans_output.png)

With 3 clusters (sizes 3, 5, 4):

| Cluster | Mean age | Mean total spending |
|---|---|---|
| 1 | 38.00 | 1,675,852.7 |
| 2 | 40.40 | 816,588.2 |
| 3 | 31.25 | 900,931.2 |

| Age | 22 | 23 | 25 | 29 | 30 | 35 | 36 | 37 | 39 | 50 | 55 | 60 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Cluster | 1 | 2 | 3 | 3 | 2 | 3 | 3 | 1 | 2 | 2 | 1 | 2 |

Cluster 1 (ages 22, 37, 55) is the high-spending segment.

## Apriori association rules

![Apriori rules](images/apriori_rules.png)

First 10 rules with minimum support = 0.01 and minimum confidence = 0.01. For example:

- `{butter milk} => {other vegetables}`: lift **1.92**
- `{ham} => {whole milk}`: confidence **0.44**, lift **1.73**
- `{sliced cheese} => {whole milk}`: confidence **0.44**, lift **1.72**

A lift above 1 means the items are bought together more often than chance would predict. These pairs can be placed close to each other on the shelves or bundled in offers.

## How to run

1. Install R (and optionally RStudio).
2. Put `grc.csv` in the same folder as the script.
3. Open the script, set the working directory to the script's folder, and run it.
4. Enter the number of clusters (2 to 4), then the minimum support and confidence (0.001 to 1) when prompted.

```r
install.packages(c("readr", "dplyr", "arules"))
```

## Note

The dataset is dummy data made for learning purposes, so the results show the method and are not real business findings.
