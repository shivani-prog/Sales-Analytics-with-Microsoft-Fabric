# Sales Analytics with Microsoft Fabric

## 📌 Overview
This project demonstrates an **end-to-end data pipeline** in Microsoft Fabric:
1. Data stored in **Lakehouse** (6 source tables)
2. Data transformed using **PySpark notebooks**
3. Data loaded into **Data Warehouse** using Delta tables
4. Relationships defined in the model
5. Visualized in **Power BI** for reporting

---

## 📂 Source Data
The Lakehouse contains the following tables:
- **Customer_Details** → DimCustomer
- **Products_Details** → DimProducts
- **Sales_Target** → DimSalesTarget
- **Order_Details** → DimOrders
- **List_of_Orders** → DimOrderList
- **FactSales** (created from joins between orders, products, customers, etc.)

---

## 🔄 Transformation Steps
Using PySpark in Fabric Notebook:
1. **Read Lakehouse tables** using `spark.read.table()`
2. Create **Surrogate Keys** for dimensions
3. Join fact and dimension tables to create `FactSales`
4. Write all tables to **Delta format** into the Data Warehouse folder

Example snippet:
```python
df_customers.write.format("delta").mode("overwrite").save("Tables/DimCustomer")
df_products.write.format("delta").mode("overwrite").save("Tables/DimProducts")
