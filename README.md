# 📊 E-Commerce Sales Analysis (Power BI)

From raw data to structured, analysis-ready datasets and an interactive dashboard using Power BI.

![Dashboard preview](images/dashboard.png)

## 🎯 Project Overview

A hands-on Power BI project covering the full workflow: importing, cleaning, transforming, combining and modelling data with Power Query Editor and the Power BI Data Model, followed by building a sales dashboard with DAX.

## ⚙️ Tasks Performed

| Area | Key Activities |
|---|---|
| 📥 Data Import | Imported Orders, Sales Target and Order Details tables |
| 🔢 Data Types | Restricted Orders to 500 rows and updated date and decimal data types |
| 🔤 Text Formatting | Converted Customer Names to Proper Case |
| 🔗 Column Creation | Merged City and State into Location |
| 📈 Custom Columns | Created Profit Margin |
| 🔄 Data Merging | Joined List of Orders and Order Details using Order ID |
| 🧹 Data Cleaning | Identified missing values and duplicate records |
| 🔍 Sorting & Filtering | Sorted Order Date and filtered records by State |
| 📊 Data Aggregation | Calculated Order Count, Average Profit, Total Amount and Monthly Target |
| 🏗️ Data Modelling | Established relationships between Orders, Order Details and Sales Target |

## 📌 Key Transformations

- **Profit Margin:** `Profit / Amount`
- **Location:** City + State
- **Orders Data:** Merged using Order ID

## 📊 Aggregation Results

| Analysis | Output |
|---|---|
| Order Count | Count of Order ID |
| Category Analysis | Average Profit by Category |
| Sub-Category Analysis | Total Amount by Sub-Category |
| Sales Target | Total Target by Month |

## 📈 Dashboard

**Actual sales:** 641K vs. **Total target:** 436K

- Every category beat its target; Electronics overshot the most (~2x)
- Phones and Electronic Games sell well but earn little profit; Bookcases are strong on both
- Orders are concentrated in Madhya Pradesh and Maharashtra, with room to grow in the south and northeast

**Visuals:** Target vs. actual by category · Average by sub-category (donut) · YTD sales trend · Map · Quantity vs. profit · Target vs. actual matrix · Sales treemap · Order count by state

## 🧮 DAX Formulas Used

```DAX
Acutual sales = SUM('Order details'[Revenue per order])

Average = AVERAGE('Order details'[Amount])

Average profit in Delhi =
CALCULATE(
    AVERAGE('Order details'[Profit]),
    FILTER('Order details', RELATED('List of orders'[State]) = "Delhi")
)

Sales Acheivement = DIVIDE([Acutual sales], [Total target], 0)

Total no of order = COUNT('Order details'[Order ID])

Total target = SUM('Sales target'[Target])

YTD sales =
TOTALYTD(
    SUM('Order details'[Amount]),
    'List of orders'[Order Date].[Date]
)
```

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query Editor
- Power Query M
- DAX
- Data Transformation
- Data Modelling
- Table Relationships

## 💡 Skills Demonstrated

Data Import · Data Cleaning · Data Transformation · Custom Columns · Conditional Logic · Data Aggregation · Data Modelling · DAX · Power Query

## 📄 Documentation

See the attached PDF (`Power_BI-DAX_formulas_used.pdf`) for a detailed explanation of each dashboard visual.

## 🚀 Project Outcome

Gained practical experience in preparing structured datasets, applying business logic, combining multiple tables and establishing relationships for analytical reporting.
