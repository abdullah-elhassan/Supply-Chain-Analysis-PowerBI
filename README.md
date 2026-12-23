# Supply Chain Analysis | Power BI

An end-to-end supply chain analysis project using Power Query and Power BI to explore product sales, profitability, inventory, production, and quality performance.

## Problem

The project analyzes a supply chain dataset covering cosmetics, skincare, and haircare products to understand revenue and profitability, evaluate inventory and production levels, and identify quality and supplier performance patterns.

## Data Source

[Kaggle – Supply Chain Analysis](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

The dataset contains **100 product records** and 24 columns.

## Tools

- Power Query
- Power BI
- DAX

## Project Steps

1. **Data Cleaning & Preparation**
   - Cleaned and transformed the dataset using Power Query.
   - Corrected data types and handled missing values.
   - Standardized unspecified values.

2. **Calculated Columns**
   - Total Costs
   - Profit
   - Profit per Unit
   - Stock vs Production
   - Stock Coverage %
   - Inspection Score

3. **DAX Measures**
   Created **18 DAX measures** to analyze:
   - Revenue and profit
   - Profit margins and cost per unit
   - Sales-to-stock ratio
   - Average product availability
   - Lead times and manufacturing time
   - Production and stock levels
   - Quality inspection results

4. **Dashboard Development**
   Built a five-page interactive Power BI dashboard:
   - Sales & Profit
   - Cost-Profit Analysis
   - Supply Chain & Production
   - Quality Analysis
   - Products Analysis

## Dashboard Screenshots

### 1. Sales & Profit
![Sales & Profit](screenshots/01-sales-profit.JPG)

### 2. Cost-Profit Analysis
![Cost-Profit Analysis](screenshots/02-cost-profit-analysis.JPG)

### 3. Supply Chain & Production
![Supply Chain & Production](screenshots/03-supply-chain-production.JPG)

### 4. Quality Analysis
![Quality Analysis](screenshots/04-quality-analysis.JPG)

### 5. Products Analysis
![Products Analysis](screenshots/05-products-analysis.JPG)

## Project Demo
[Watch the project demo on LinkedIn](https://www.linkedin.com/posts/abdullah-elhassan_powerbi-supplychainanalytics-dataanalytics-ugcPost-7345868024123453441-E8d_/?utm_source=share&utm_medium=member_desktop&rcm=ACoAADyYnc8BlDgAvZFTv5wfwCeB488GtU_faFo)

## Key Results
- Total revenue reached approximately **577.6K**, with total costs of approximately **58.2K**.
- Skincare generated the highest revenue (241.6K), followed by Haircare (174.5K) and Cosmetics (161.5K).
- Cosmetics had the lowest average defect rate (1.92), while Haircare had the highest (2.48).
- Supplier John recorded the highest revenue (157.5K), the lowest defect rate (1.80), and the shortest manufacturing time (12.6 days).
- Supplier Lena recorded the highest defect rate (2.66) and the longest manufacturing time (16.3 days).
- Mumbai and Kolkata recorded the highest revenue, at approximately 137.8K and 137.1K, respectively.
- Quality inspections included 23 Pass, 36 Fail, and 41 Pending results.
- Total stock was 4,777 units compared with 56,784 units of production.
- Average product availability score was approximately 48, with values ranging from 1 to 100.

## Recommendations
- Review supplier performance, particularly Lena's defect rate and manufacturing time.
- Investigate failed inspections and follow up on pending quality results.
- Review the gap between production volume and stock levels.
- Use supplier performance benchmarks to identify opportunities for operational improvement.

## Limitations
- The dataset contains only 100 product records, so findings are descriptive and may not represent broader supply chain operations.
- The dataset does not provide a complete product-level cost structure or COGS. Therefore, the calculated profit and profit margin reflect only the costs included in the dataset and should not be interpreted as actual net profit.
- The Sales-to-Stock Ratio is a simplified ratio of units sold to stock levels. It is not the standard inventory turnover metric, which typically uses COGS divided by average inventory.
- 41 quality inspection records are marked as Pending and require further follow-up.

## Project Files
- `screenshots/` – Dashboard screenshots.
