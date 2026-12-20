# E-Commerce Customer Behaviour & Revenue Analysis

An exploratory data analysis project investigating customer purchasing patterns, revenue trends, brand performance, and product-level performance using Python.

## Project Overview

This project analyzes e-commerce transaction data to uncover patterns in customer behaviour and business performance.

The analysis explores:
- Customer purchase frequency and spending patterns
- First-time versus returning customer behaviour
- Revenue trends and unusual sales spikes
- Brand and category-level performance
- Product segmentation based on purchase volume and revenue

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Kaggle Notebooks

## Dataset Overview

The analysis uses e-commerce purchase event data.

| Metric | Value |
|---|---:|
| Purchase records | 263,797 |
| Unique customers | 28,220 |
| Unique products | 27,376 |
| Unique brands | 227 |
| Total revenue | ₹13,21,535.48 |

## Analysis Performed

### 1. Customer Behaviour Analysis
- Segmented customers based on purchase frequency.
- Compared first-time and returning customers.
- Analyzed customer spending and purchase activity.

### 2. Revenue and Brand Analysis
- Examined daily revenue trends.
- Identified unusually high-revenue days.
- Compared brand performance during revenue spikes.

### 3. Category Performance
- Ranked categories by purchase volume and revenue.
- Compared average purchase prices across categories.

### 4. Product Performance
- Compared products by purchase volume and revenue.
- Segmented products into four performance groups:
  - High Volume – High Revenue
  - High Volume – Low Revenue
  - Low Volume – High Revenue
  - Low Volume – Low Revenue

## Key Findings

- Customers making repeat purchases form a substantial portion of the customer base.
- Customers purchasing more frequently contribute disproportionately to revenue.
- January 27 and January 28 show significant revenue spikes.
- High Volume – High Revenue products contribute approximately 73.3% of product revenue.
- Low Volume – Low Revenue products represent a substantial portion of the product catalogue.

## Business Recommendations

- Introduce loyalty programmes to encourage repeat purchases.
- Prioritize inventory availability for high-performing products.
- Investigate the factors behind unusual revenue spikes.
- Explore targeted promotions for high-value, low-volume products.
- Review the profitability and strategic value of low-performing products.

## Data Validation

Revenue was reconciled across purchase-level and aggregated product-level data.

- Original purchase revenue: ₹13,21,535.48
- Segmented product revenue: ₹13,21,535.48
- Revenue difference: ₹0.00

All 27,376 unique products were accounted for in the product segmentation.

## Project Structure

```text
ecommerce-customer-revenue-analysis/
│
├── README.md
├── ecommerce_analysis.ipynb
└── images/
    └── visualizations/
```

## Conclusion

This project demonstrates how exploratory data analysis can transform raw e-commerce transactions into actionable insights about customer retention, revenue generation, brand performance, and product strategy.



## Project Structure

- `ecommerce-funnel-ab-testing.ipynb` — Complete exploratory data analysis and customer behaviour analysis.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

E-commerce purchase-event data covering January 2020.

## Limitations

- The analysis covers one month of purchase events.
- Purchase events should not be interpreted as distinct orders.
- Customer first-time status refers to the first purchase observed in this dataset.
- Category analysis covers only records with available category information.
- Revenue analysis does not account for costs or profit margins.
