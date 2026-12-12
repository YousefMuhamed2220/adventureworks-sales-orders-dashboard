# AdventureWorks Sales Orders Dashboard

An interactive Power BI dashboard analyzing **31K sales orders** and **$123M in total due** from the AdventureWorks dataset, built on a star schema model with custom DAX measures, a tooltip page, and a drill-through page.

![Dashboard](dashboard.png.png)

---

## Tools
- **Power BI Desktop**: Power Query, Data Modeling, DAX
- **Data:** AdventureWorks sales orders

---

## Data Model
A **star schema** with one fact table (`Fact Sales`) and five dimensions: `Date`, `Product Dim`, `Territory Dim`, `Person Dim`, and `ShipMethod Dim`.

The `Date` table connects to the fact table through **three relationships**:
- **Order Date**: active
- **Ship Date**: inactive
- **Due Date**: inactive

![Data Model](model.png.png)

---

## Key DAX
The inactive relationships are activated inside measures using `USERELATIONSHIP`, so all three dates can be compared on one chart:

```DAX
Orders by Ship Date =
CALCULATE([Total Orders], USERELATIONSHIP('Fact Sales'[ShipDate], 'Date'[Date]))

Orders by Due Date =
CALCULATE([Total Orders], USERELATIONSHIP('Fact Sales'[DueDate], 'Date'[Date]))
```

![USERELATIONSHIP](userelationship.png.png)

All measures are organized in a dedicated **Measures table**:

![Measures](measures.png.png)

---

## Dashboard Features
**KPI Cards:** Total Orders, Total Due, Total SubTotal, Total Tax, Total Freight, Shipped Orders

**Visuals:**
- Orders by Order, Ship & Due Date (line chart with a Year → Month hierarchy)
- Top 10 Sales Persons by Total Due
- Total Due vs Total Orders by Territory (combo chart with a secondary axis)
- Total Quantity by Category
- Total Orders by Ship Method
- Total Orders by Order Type (Online vs Offline)

**Filters:** Date, Territory Group, Category

![Line Chart](line-chart.png.png)

---

## Interactivity

### Custom Tooltip
Hovering over any territory shows a custom-designed tooltip page with its key figures.

![Tooltip](tooltip.png.png)

### Drill Through
Right-click any category → **Drill through** → **Category Details** to see the subcategory and product breakdown.

![Drill Through](drill-through.png.png)

### Slicers in Action
All visuals respond together to the filters.

**2023 + Europe**
![Filter 2023 Europe](filter-2023-europe.png.png)

**North America + Clothing**
![Filter Clothing](filter-clothing.png.png)

---

## Key Insights
- **Online orders** make up **87.9%** of all orders (28K vs 4K offline).
- **Linda Mitchell** is the top sales person with **$11.7M** in total due.
- **Southwest** brings the highest total due, while **Australia** has the most orders but a lower total due.
- **Bikes** lead in quantity sold (**90K** units).
- **XRQ - Truck Ground** handles most orders (**28K**).

---

## How to Use
1. Download `Project3_dashboardd3.pbix`
2. Open it in **Power BI Desktop**
3. Use the slicers, hover over visuals for tooltips, and right-click a category to drill through

---

**Author:** Yousef Morsy
