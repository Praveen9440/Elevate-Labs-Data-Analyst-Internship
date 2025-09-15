# Task 3: SQL Data Analysis

## Objective
To demonstrate comprehensive SQL data analysis techniques using Python and SQLite database, performing various SQL operations including data selection, filtering, aggregation, and joins to extract meaningful business insights from the Superstore dataset.

## Dataset Used
The analysis was performed on the `Sample - Superstore.csv` dataset, which contains retail sales data with 9,994 records and 21 columns covering order information, customer details, product categories, sales metrics, and regional data.

## Key SQL Analysis Techniques Demonstrated

### 1. **Data Preparation for SQL**
- **Column Name Cleaning**: Converted column names to SQL-friendly format by replacing spaces and special characters with underscores
- **Database Setup**: Created an in-memory SQLite database and loaded the cleaned DataFrame as a 'sales' table
- **Data Structure**: Successfully created a table with 9,994 records and 21 columns with proper data types

### 2. **Query 1: Selection & Filtering**
- **Objective**: Extract Technology category sales from the West region, ordered by profit
- **SQL Techniques Used**:
  - `SELECT` with specific column selection
  - `WHERE` clause with multiple conditions (Category = 'Technology' AND Region = 'West')
  - `ORDER BY` for descending profit sorting
- **Key Findings**:
  - 599 Technology sales records in West region
  - Total Sales: $251,991.83
  - Total Profit: $44,303.65
  - Average Profit: $73.96
  - Highest Profit: $6,719.98 (Canon imageCLASS 2200 Advanced Copier)

### 3. **Query 2: Aggregation Analysis**
- **Objective**: Analyze sales performance by product sub-category using aggregation functions
- **SQL Techniques Used**:
  - `GROUP BY` for sub-category grouping
  - `COUNT()` for order counting
  - `SUM()` for total sales and profit calculation
  - `AVG()` for average calculations
  - `ROUND()` for decimal precision
- **Key Findings**:
  - 17 different sub-categories analyzed
  - Total Orders: 9,994 across all sub-categories
  - Total Sales: $2,297,200.86
  - Total Profit: $286,397.02
  - **Best Performing**: Copiers ($55,617.82 total profit)
  - **Worst Performing**: Tables (-$17,725.48 total profit)

### 4. **Query 3: JOIN Operations**
- **Objective**: Demonstrate JOIN functionality by creating a managers table and analyzing sales performance by region manager
- **SQL Techniques Used**:
  - `LEFT JOIN` between sales and managers tables
  - `GROUP BY` with multiple columns
  - Calculated fields (Profit Margin Percentage)
  - Complex aggregation with multiple metrics
- **Key Findings**:
  - 4 regional managers analyzed
  - **Top Performer**: Sarah Johnson (West) - $725,457.82 total sales
  - **Highest Profit Margin**: Sarah Johnson - 14.94%
  - **Most Orders**: Sarah Johnson - 3,203 orders
  - **Territory Performance**: Large territories (West, Central) outperformed smaller ones

## Technical Implementation

### Database Management
- **Database Type**: In-memory SQLite database
- **Tables Created**: 
  - `sales` (main dataset with 9,994 records)
  - `managers` (custom table with 4 regional managers)
- **Data Types**: Properly mapped (INTEGER, TEXT, REAL) for optimal query performance

### SQL Query Structure
- **Query 1**: Basic filtering and sorting (7 columns selected)
- **Query 2**: Complex aggregation with 8 calculated metrics
- **Query 3**: Advanced JOIN with 10 calculated performance metrics

### Performance Metrics Calculated
- Total and average sales by category/sub-category
- Profit margins and profitability analysis
- Order volume and frequency metrics
- Regional performance comparisons
- Manager effectiveness analysis

## Business Insights Derived

### Product Performance
- **Technology Category**: Strong performer with high-profit margins
- **Copiers Sub-category**: Most profitable with 817.91% average profit
- **Tables Sub-category**: Loss-making with negative profit margins

### Regional Analysis
- **West Region**: Highest performing region with best manager
- **Territory Size Impact**: Large territories show better performance
- **Manager Effectiveness**: Sarah Johnson demonstrates superior performance across all metrics

### Sales Optimization Opportunities
- Focus on high-margin products (Copiers, Technology accessories)
- Address underperforming sub-categories (Tables, Bookcases)
- Leverage successful regional strategies across all territories
- Implement best practices from top-performing managers

## Final Outcome

The SQL analysis successfully demonstrated advanced data analysis capabilities using SQL queries, providing comprehensive business insights into:

- **Product Performance**: Clear identification of profitable vs. loss-making product lines
- **Regional Performance**: Quantified regional sales effectiveness and manager performance
- **Sales Optimization**: Data-driven recommendations for business improvement
- **Technical Proficiency**: Mastery of SQL operations including SELECT, WHERE, GROUP BY, JOIN, and aggregation functions

The analysis provides a solid foundation for data-driven decision making and demonstrates the power of SQL for extracting meaningful business intelligence from large datasets.

