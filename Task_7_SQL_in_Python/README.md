# Task 7: SQL in Python with Persistent SQLite Database

## Objective
To demonstrate the integration of SQL with Python using a persistent SQLite database, showcasing how to create, populate, query, and visualize data from a physical database file. This task focuses on practical database operations and data persistence for real-world applications.

## Project Overview
This project creates a complete data pipeline using Python and SQLite, from data creation to visualization, with persistent storage that survives beyond the Python session. The analysis uses a sample product sales dataset to demonstrate revenue analysis and business intelligence.

## Dataset Description
**Sample Product Sales Data**:
- **10 sales records** across 4 product categories
- **Products**: Laptop, Mouse, Keyboard, Monitor
- **Metrics**: Quantity sold, Price per item, Calculated total revenue
- **Data Structure**: Simple but realistic e-commerce transaction data

## Technical Implementation

### 1. **Data Creation & Preparation**
- **Library Setup**: Imported pandas and sqlite3 for data manipulation and database operations
- **Sample Data Generation**: Created realistic product sales data with varying quantities and prices
- **Data Validation**: Ensured data integrity and proper data types before database storage

**Sample Data Structure**:
```python
data = {
    'product_name': ['Laptop', 'Mouse', 'Keyboard', 'Monitor', ...],
    'quantity_sold': [2, 5, 3, 1, ...],
    'price_per_item': [1200, 25, 75, 300, ...]
}
```

### 2. **Database Creation & Population**
- **Database File**: Created persistent `sales_data.db` SQLite database file
- **Table Creation**: Used pandas `.to_sql()` method to create 'sales' table
- **Data Persistence**: Ensured data survives beyond Python session
- **Verification**: Confirmed successful data storage with query validation

**Database Operations**:
- `sqlite3.connect('sales_data.db')` - Create persistent database connection
- `df.to_sql('sales', conn, if_exists='replace', index=False)` - Write DataFrame to database
- `PRAGMA table_info(sales)` - Verify table structure and data types

### 3. **SQL Query Implementation**
**Revenue Analysis Query**:
```sql
SELECT 
    product_name,
    SUM(quantity_sold * price_per_item) as total_revenue,
    SUM(quantity_sold) as total_quantity_sold,
    AVG(price_per_item) as avg_price_per_item
FROM sales
GROUP BY product_name
ORDER BY total_revenue DESC
```

**SQL Techniques Demonstrated**:
- `SUM()` - Aggregate revenue calculations
- `GROUP BY` - Product-level aggregation
- `ORDER BY` - Revenue-based sorting
- `AVG()` - Average price calculations

### 4. **Data Visualization**
- **Chart Type**: Professional bar chart using matplotlib
- **Visualization Features**:
  - Color-coded bars for different products
  - Value labels on top of bars
  - Professional formatting and styling
  - Grid lines and proper axis labels
- **Business Intelligence**: Clear visual representation of product performance

## Key Results & Analysis

### **Revenue Summary by Product**:
1. **Laptop**: £7,200 total revenue (6 units sold, £1,200 avg price)
2. **Monitor**: £900 total revenue (3 units sold, £300 avg price)
3. **Mouse**: £425 total revenue (17 units sold, £25 avg price)
4. **Keyboard**: £375 total revenue (5 units sold, £75 avg price)

### **Business Insights**:
- **Total Revenue**: £8,900 across all products
- **Highest Revenue Product**: Laptop (80.9% of total revenue)
- **Volume Leader**: Mouse (17 units sold - highest quantity)
- **Price Range**: £25 (Mouse) to £1,200 (Laptop)
- **Revenue Distribution**: Highly skewed toward high-value products

## Technical Achievements

### **Database Management**:
- **Persistent Storage**: Database file (8,192 bytes) survives Python session
- **Data Integrity**: Verified data consistency through multiple queries
- **Table Structure**: Properly defined schema with appropriate data types
- **Connection Management**: Proper database connection handling and cleanup

### **SQL Integration**:
- **Query Execution**: Successful SQL query processing in Python environment
- **Data Retrieval**: Efficient data extraction using pandas `read_sql_query()`
- **Aggregation Functions**: Mastery of SUM, AVG, and GROUP BY operations
- **Result Processing**: Seamless conversion from SQL results to pandas DataFrames

### **Data Visualization**:
- **Professional Charts**: Publication-ready bar chart with proper formatting
- **Value Annotations**: Clear data labels for easy interpretation
- **Color Coding**: Distinct colors for different product categories
- **Layout Optimization**: Proper spacing and label positioning

## Business Applications

### **Revenue Analysis**:
- **Product Performance**: Clear identification of revenue leaders
- **Pricing Strategy**: Understanding of price vs. volume relationships
- **Inventory Planning**: Data-driven decisions for stock management
- **Sales Optimization**: Focus on high-revenue products

### **Database Benefits**:
- **Data Persistence**: Long-term storage of business data
- **Query Flexibility**: Easy access to different data views
- **Scalability**: Foundation for larger datasets
- **Integration**: Seamless Python-SQL workflow

## Technical Skills Demonstrated

### **Python Libraries**:
- **Pandas**: Data manipulation and analysis
- **SQLite3**: Database operations and SQL execution
- **Matplotlib**: Data visualization and charting

### **SQL Operations**:
- **Data Definition**: Table creation and schema management
- **Data Manipulation**: INSERT operations via pandas integration
- **Data Querying**: SELECT with aggregation and grouping
- **Database Administration**: Connection management and verification

### **Data Pipeline**:
- **Data Creation**: Programmatic data generation
- **Data Storage**: Persistent database storage
- **Data Retrieval**: SQL-based data extraction
- **Data Visualization**: Business intelligence presentation

## File Structure
```
Task_7_SQL_in_Python/
├── task7_sql_integration.ipynb    # Main analysis notebook
├── sales_data.db                  # Persistent SQLite database (8,192 bytes)
└── README.md                      # This documentation
```

## Conclusion

This project successfully demonstrates the practical integration of SQL with Python for business data analysis. The implementation showcases:

- **Complete Data Pipeline**: From creation to visualization
- **Persistent Storage**: Database that survives beyond Python sessions
- **Professional Analysis**: Revenue analysis with clear business insights
- **Technical Proficiency**: Mastery of pandas, SQLite, and matplotlib integration

The project provides a solid foundation for real-world data analysis applications where persistent storage and SQL querying are essential for business intelligence and decision-making processes.

