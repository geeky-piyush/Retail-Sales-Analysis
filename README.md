# Retail Sales Analysis — MySQL & Python

**Project Type: Database Normalization & Business Intelligence**

---

## Problem Statement

Retail businesses often struggle to extract actionable insights from raw, unstructured transactional data. This project addresses that challenge by transforming a large denormalized retail dataset into a normalized relational database and performing end-to-end business intelligence analysis — uncovering revenue drivers, regional performance gaps, customer behavior patterns, and seasonal trends.

---

## Dataset

**File:** `retail_sales_analysis_store.csv`

A comprehensive retail store dataset containing 209,874 data points across 21 attributes:

- **Orders:** Order IDs, dates, and shipping details
- **Customers:** Demographics and segmentation (Consumer, Corporate, Home Office)
- **Products:** Categories, subcategories, and product specifications
- **Geography:** Regional distribution across US states and cities
- **Financials:** Sales, profit, discount, and quantity data

---

## Analysis Logic

### 1. Database Normalization — `retail_sales_analysis.sql`

The raw single-table structure was normalized into five relational tables to eliminate redundancy and improve query performance:

| Table | Description |
|-------|-------------|
| `customers` | Customer information and segmentation |
| `locations` | Geographic data with unique location identifiers |
| `products` | Product catalog with categories and subcategories |
| `orders` | Order header information with foreign key relationships |
| `order_items` | Order line items acting as a junction table |

This normalization achieved significant storage reduction and enabled efficient joins for downstream business queries.

### 2. Exploratory & Business Intelligence Analysis — `retail_sales_analysis.ipynb`

Analysis was performed using Python across four key business dimensions:

- **Product Performance:** Sales and profit margin breakdown by category and subcategory
- **Regional Performance:** Sales distribution and profitability across US regions and states
- **Customer Segmentation:** Revenue and behavioral analysis by customer segment
- **Temporal Trends:** Seasonality patterns and year-over-year growth

---

## Key Insights

### Product Category

Technology leads in revenue at $836K in total sales but carries variable profit margins due to discounting. Office Supplies demonstrates more consistent profitability despite lower sales volume. Furniture underperforms relative to its sales contribution, showing the weakest profit margins across all categories.

### Regional Performance

The West region accounts for 31.6% of total sales with a 14.9% profit margin, making it the most valuable market. California, New York, and Texas are the top-performing states by revenue. The East and West regions outperform Central and South in overall operational efficiency.

### Customer Segments

The Consumer segment dominates with 51.6% of customers and the highest total sales at $1.16M. The Home Office segment, while the smallest at 18.7% of customers, generates the highest average order value at $241, positioning it as a high-value premium segment. The Corporate segment offers a balance between order volume and average order value.

### Temporal Trends

Clear year-end sales peaks indicate strong seasonality across all years in the dataset. A significant growth spike was observed in late 2017. A sales-profit correlation of 0.716 confirms that higher sales generally translate to higher profit, though aggressive discounting measurably compresses margins.

---

## Future Recommendations

**Discount Strategy Review**
High discounts in the Furniture category are eroding profit margins. Implementing a targeted discount cap policy could improve profitability without a significant loss in sales volume.

**Geographic Expansion**
Further investment in the West region is justified by its performance metrics. Simultaneously, the South and Central regions represent underleveraged markets worth exploring with tailored regional strategies.

**Home Office Segment Retention**
Despite being the smallest segment, Home Office customers deliver the highest average order value. A dedicated retention and upsell strategy for this segment could yield a disproportionately high return on investment.

**Inventory Planning**
Historical seasonal patterns should be used to optimize stock levels ahead of year-end demand peaks, reducing both stockout risks and excess inventory carrying costs.

**Predictive Modeling**
Building a sales forecasting model using historical temporal data would support proactive financial planning and more accurate demand forecasting across product categories and regions.

---

## Technologies Used

| Tool | Purpose |
|------|---------|
| MySQL | Database design, normalization, and querying |
| Python — pandas, numpy | Data cleaning and processing |
| Python — matplotlib, seaborn, plotly | Data visualization |
| VS Code | Development environment for Python analysis |
| Markdown | Project documentation |

---

*This project demonstrates end-to-end data analyst skills spanning data engineering, relational database design, exploratory data analysis, and business intelligence reporting.*
