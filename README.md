# Inventory & Supply Chain Performance Dashboard (Power BI)

End-to-end two-page Power BI dashboard analyzing **1,200 supply chain records (2020–2024)** across **640,671 units sold**, covering inventory turnover, Days Sales of Inventory (DSI), warehouse space utilization, supplier reliability, landed unit costs, and order fulfillment status.

## Dashboard Preview

### Page 1: Inventory & Supply Chain Analysis
![Inventory & Supply Chain Analysis](<Inventory and Supply Chain Management Analysis Dashboard.png>)

### Page 2: Supplier & Warehouse Operations Analysis
![Supplier & Warehouse Operations Analysis](<Supplier & Warehouse Operations Analysis.png>)

## Dashboard Architecture

### Page 1: Inventory & Supply Chain Analysis (Executive Overview)
- **Executive KPI Strip**:
  - **Warehouse Utilisation**: `34.08%`
  - **Days Sales of Inventory (DSI)**: `15.55` days
  - **Inventory Turnover Ratio**: `23.47`
  - **Backorder Rate**: `9.67%`
  - **Order Accuracy**: `91.33%`
- **Interactive Slicers**: `Category` and `Region` dropdown slicers, paired with a **Reset Filters** bookmark button.
- **Visuals**:
  - **Warehouse Utilisation Gauge** (`34.08%`)
  - **Sum of Transportation Cost by Category and Region** (clustered column chart)
  - **Sum of Units Sold by Year** (`2020–2024` trend line)
  - **Average of Lead Time by Category** (`15.74` days overall average; donut chart)
  - **Count of Backorder by Order Status** (`Fulfilled: 838`, `Pending: 248`, `Canceled: 114`)
  - **Sum of Inventory Level by Category and Region** (100% stacked bar chart)

### Page 2: Supplier & Warehouse Operations Analysis (Operational Diagnostics)
- **Fulfillment KPI Strip**: `Total Orders` (`1,200`), `Average Lead Time` (`15.74` days), `Order Accuracy` (`91.33%`), and `Backorder Rate` (`9.67%`).
- **Interactive Slicers**: `Supplier`, `Warehouse`, `Category`, and `Region` dropdown slicers, paired with a **Reset Filters** bookmark button.
- **Supplier Performance Matrix (`Supplier A–D`)**: Compares order volume, units sold, backorder rate, order accuracy, average lead time, transportation cost/unit, COGS/unit, and total landed cost/unit with conditional formatting.
- **Warehouse Efficiency Comparison**: Compares `Warehouse 1`, `Warehouse 2`, and `Warehouse 3` across utilization, order accuracy, and backorder rate.
- **Total Orders by Order Status**: Donut breakdown of order fulfillment status.

## Key Insights & Data Validation Notes
- **Stock Coverage vs. Lead Time**: Average DSI (`15.55` days) sits slightly below average lead time (`15.74` days), highlighting replenishment timing sensitivity alongside a `9.67%` backorder rate.
- **Supplier Trade-offs**: `Supplier A` leads on lowest backorder rate (`7.05%`), lowest transportation cost/unit (`$14.09`), and lowest landed cost/unit (`$123.15`), whereas `Supplier D` has the highest backorder rate (`12.21%`) and `Supplier C` has the lowest order accuracy (`89.45%`).
- **Warehouse Differences**: `Warehouse 3` achieves the highest order accuracy (`92.56%`) and lowest backorder rate (`8.44%`), while `Warehouse 2` shows the highest utilization (`35.11%`) and shortest average lead time (`15.48` days).
- **Dataset Anomaly Flagged**: The `2021` period contains only **1 record** (`761` units), which is noted during trend interpretation rather than treated as full-year volume.

## Tools & Features Used
- **Power BI Desktop**: Data modeling, custom DAX measures, interactive slicers, bookmarks, and conditional formatting.
