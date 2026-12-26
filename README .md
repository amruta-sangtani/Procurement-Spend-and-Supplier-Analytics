# Procurement Spend & Supplier Analytics

An interactive Power BI project for exploring procurement value, supplier contributions, negotiated pricing, compliance, delivery lead time, product defects, and cancelled purchase orders.

> **Project type:** Data Analytics / Business Intelligence  
> **Main tool:** Microsoft Power BI Desktop  
> **Dataset:** Procurement KPI Analysis Dataset (Kaggle)

---

## Dashboard Preview

The report contains four pages. Add your real Power BI screenshots to the `Screenshots` folder using the filenames shown below. The images will then appear automatically in this section on GitHub.

### 1. Procurement Overview

![Procurement Overview](Screenshots/Procurement_Overview.png)

### 2. Supplier Analysis

![Supplier Analysis](Screenshots/Supplier_Analysis.png)

### 3. Spend & Cost Analysis

![Spend and Cost Analysis](Screenshots/Spend_Cost_Analysis.png)

### 4. Delivery & Quality Analysis

![Delivery and Quality Analysis](Screenshots/Delivery_Quality_Analysis.png)

---

## 1. Project Overview

Procurement teams need to understand how purchase orders, suppliers, prices, compliance, delivery times, and product quality relate to one another.

This project uses Power BI to turn a procurement dataset into an interactive report. Users can explore the data by supplier, item category, order date, and order status.

The report is organised into four pages:

- Procurement Overview
- Supplier Analysis
- Spend & Cost Analysis
- Delivery & Quality Analysis

## 2. Project Objectives

- Understand procurement value across suppliers and item categories.
- Review purchase order status and procurement trends over time.
- Compare original and negotiated procurement values.
- Calculate potential savings from negotiated prices.
- Compare supplier compliance and defect rates.
- Review average delivery lead time and cancelled orders.
- Build an interactive report with synced slicers and page navigation.

## 3. Dataset

**Dataset name:** Procurement KPI Analysis Dataset  
**Source:** [Kaggle – Procurement KPI Analysis Dataset](https://www.kaggle.com/shahriarkabir/procurement-kpi-analysis-dataset)

The dataset used for this project contains 777 records and 11 columns.

| Column | Description |
|---|---|
| `PO_ID` | Purchase order identifier |
| `Supplier` | Supplier name |
| `Order_Date` | Date of the purchase order |
| `Delivery_Date` | Recorded delivery date |
| `Item_Category` | Category of the purchased item |
| `Order_Status` | Status of the purchase order |
| `Quantity` | Quantity ordered |
| `Unit_Price` | Original unit price |
| `Negotiated_Price` | Negotiated unit price |
| `Defective_Units` | Number of defective units recorded |
| `Compliance` | Compliance indicator (Yes/No) |

### Dataset summary

- Records: 777
- Columns: 11
- Suppliers: 5
- Item categories: 5
- Order statuses: 4
- Date range in the dataset: January 2022 to January 2024

The dataset is the source for the report's procurement, supplier, pricing, compliance, delivery, and quality analysis.

## 4. Tools and Technologies

- **Microsoft Power BI Desktop** – report building and data visualisation.
- **Power Query** – data inspection and preparation.
- **DAX** – calculated columns and measures.
- **Kaggle** – dataset source.

## 5. Data Preparation and Quality Checks

The dataset was reviewed for duplicate records, missing values, invalid dates, and numerical issues.

Checks identified:

- No duplicate rows.
- 87 missing values in `Delivery_Date`.
- 136 missing values in `Defective_Units`.
- One record where `Delivery_Date` is earlier than `Order_Date`.
- No negative values in the quantity and price columns.

### Handling and interpretation

- Missing delivery dates are not treated as zero-day deliveries.
- Missing defective-unit values are excluded from the defect-rate numerator and from the corresponding quantity denominator.
- Delivery lead time is left blank when either date is missing or when the delivery date is earlier than the order date.
- The report does not claim on-time delivery performance because the dataset does not provide a promised or scheduled delivery date.

## 6. Key Performance Indicators

The report includes the following measures:

| KPI | Meaning |
|---|---|
| Total Purchase Orders | Number of distinct purchase order IDs |
| Total Suppliers | Number of distinct suppliers |
| Total Procurement Value | Sum of quantity multiplied by original unit price |
| Negotiated Procurement Value | Sum of quantity multiplied by negotiated unit price |
| Potential Negotiated Savings | Difference between original and negotiated procurement values |
| Compliance Rate | Share of purchase orders marked `Yes` for compliance |
| Average Delivery Lead Time | Average number of calendar days between order and delivery for valid date pairs |
| Defect Rate | Defective units as a percentage of quantity for records with a recorded defective-unit value |
| Cancelled Orders | Number of purchase orders with `Cancelled` status |

### Baseline KPI values

The following are the unfiltered values checked during project validation:

| KPI | Baseline value |
|---|---:|
| Total Purchase Orders | 777 |
| Total Suppliers | 5 |
| Total Procurement Value | ₹49,304,822.86 |
| Negotiated Procurement Value | ₹45,373,696.39 |
| Potential Negotiated Savings | ₹3,931,126.47 |
| Compliance Rate | 82.37% |
| Cancelled Orders | 63 |

The average delivery lead time and defect rate are displayed in the report; their exact baseline values should be read from the final saved report rather than guessed.

### Example DAX measures

**Total Purchase Orders**
```dax
Total Purchase Orders =
DISTINCTCOUNT('Procurement'[PO_ID])
```

**Total Suppliers**
```dax
Total Suppliers =
DISTINCTCOUNT('Procurement'[Supplier])
```

**Total Procurement Value**
```dax
Total Procurement Value =
SUMX(
    'Procurement',
    'Procurement'[Quantity] * 'Procurement'[Unit_Price]
)
```

**Negotiated Procurement Value**
```dax
Negotiated Procurement Value =
SUMX(
    'Procurement',
    'Procurement'[Quantity] * 'Procurement'[Negotiated_Price]
)
```

**Potential Negotiated Savings**
```dax
Potential Negotiated Savings =
[Total Procurement Value] - [Negotiated Procurement Value]
```

**Compliance Rate**
```dax
Compliance Rate =
DIVIDE(
    CALCULATE(
        [Total Purchase Orders],
        'Procurement'[Compliance] = "Yes"
    ),
    [Total Purchase Orders],
    0
) * 100
```

**Cancelled Orders**
```dax
Cancelled Orders =
CALCULATE(
    [Total Purchase Orders],
    'Procurement'[Order_Status] = "Cancelled"
)
```

**Average Delivery Lead Time**
```dax
Average Delivery Lead Time =
AVERAGE('Procurement'[Delivery Lead Time])
```

## 7. Dashboard Pages and Visuals

### Page 1 – Procurement Overview

Provides a high-level view of procurement activity.

Includes:
- KPI cards for total purchase orders, total suppliers, total procurement value, and compliance rate.
- Purchase orders by status.
- Procurement value by item category.
- Procurement value over time.
- Procurement value by supplier.

### Page 2 – Supplier Analysis

Compares suppliers using procurement and quality-related indicators.

Includes:
- Total suppliers, total procurement value, and potential negotiated savings.
- Procurement value by supplier.
- Compliance by supplier.
- Defect rate by supplier.
- Supplier summary table with purchase order count, procurement value, compliance rate, and defect rate.

### Page 3 – Spend & Cost Analysis

Compares original and negotiated procurement values.

Includes:
- Total procurement value.
- Negotiated procurement value.
- Potential negotiated savings.
- Original versus negotiated procurement value by supplier.
- Potential negotiated savings by supplier.
- Original versus negotiated procurement value by item category.
- Potential negotiated savings by item category.

### Page 4 – Delivery & Quality Analysis

Reviews delivery lead time, product defects, and cancelled orders.

Includes:
- Average delivery lead time.
- Defect rate.
- Cancelled orders.
- Average delivery lead time by supplier.
- Defect rate by item category.
- Cancelled orders by supplier.
- Supplier quality and delivery summary table.

## 8. Interactivity

The report includes four slicers:

- Supplier
- Item Category
- Order Date
- Order Status

The slicers are synchronised across all four pages. The report also includes interactive visual filtering and a page navigator to move between the four report pages.

## 9. Findings and Business Questions

Use the report to investigate questions such as:

- Which suppliers account for the highest procurement value?
- Which item categories account for the largest procurement value?
- How does negotiated procurement value compare with original procurement value?
- Which suppliers have higher or lower compliance rates?
- Which suppliers or categories show higher defect rates?
- How does average delivery lead time vary by supplier?
- Which suppliers account for more cancelled orders?

**Add three to five specific findings here after reviewing the final charts.** Include the supplier/category name and the value shown in the report. Do not make claims that are not supported by the data.

## 10. Important Limitations

The measures in this report need to be interpreted carefully:

- **Procurement value is an order-value calculation**, based on quantity multiplied by unit price. It is not proof of invoices paid or cash actually spent.
- **Potential negotiated savings** are calculated from the difference between original and negotiated prices. They are not confirmed realised savings.
- The dataset does not contain budget values, so budget utilisation cannot be calculated.
- The dataset does not contain promised delivery dates, so on-time delivery performance cannot be calculated.
- The dataset does not provide actual invoice or payment records.
- Missing defective-unit values limit the records included in the defect-rate calculation.
- Average delivery lead time uses valid order and delivery date pairs only.
- The report compares available supplier indicators; it does not calculate an independently verified overall supplier performance score.

## 11. How to Open the Project

1. Download the `.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI asks for the source-data location, select the downloaded CSV file or update the data source path.
4. Refresh the report if required.
5. Use the slicers and page navigator to explore the report.

## 12. Repository Structure

After adding the screenshots, organise the repository like this:

```text
Procurement-Spend-and-Supplier-Analytics/
│
├── README.md
├── Procurement_Spend_and_Supplier_Analytics.pbix
├── Procurement KPI Analysis Dataset.csv   (only if redistribution is permitted)
│
└── Screenshots/
    ├── Procurement_Overview.png
    ├── Supplier_Analysis.png
    ├── Spend_Cost_Analysis.png
    └── Delivery_Quality_Analysis.png
```

If the Kaggle dataset's licence does not permit redistribution, do not upload the CSV. Keep the Kaggle source link in this README and explain how to obtain the dataset.

## 13. Conclusion

This project demonstrates the use of Power BI, Power Query, and DAX to prepare procurement data, define business-focused KPIs, and build an interactive multi-page report.

It provides a practical view of procurement value, supplier comparisons, negotiated pricing, compliance, delivery lead time, product defects, and cancelled orders while documenting the limitations of the available data.

---

**Built as a Data Analytics portfolio project using Microsoft Power BI.**
