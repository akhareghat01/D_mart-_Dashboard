# 🛒 D-Mart Product & Pricing Analysis Dashboard

<p align="center">
  <b>Interactive Power BI Dashboard</b><br>
  Product Catalogue • Category Insights • Brand Analysis • Pricing & Discounts
</p>

---

## 📌 Project Overview

The **D-Mart Product & Pricing Analysis Dashboard** is an interactive Power BI project built to explore a retail product catalogue. It provides a consolidated view of product availability in the catalogue, brand and category distribution, pack-size patterns, listed prices, discounted prices, and discount percentages.

The report is organized into five pages so users can move from a high-level overview to more detailed product, brand, category, and pricing analysis.

> **Important data note:** This dataset represents product catalogue information. It does not contain transaction-level sales, customer, order, revenue, inventory-stock, or transaction-date data. Therefore, this dashboard analyzes catalogue and pricing patterns; it should not be interpreted as a sales or stock-performance report. The `Quantity` field contains pack-size descriptions (for example, 100 gm, 500 gm, or 1 kg), not stock counts.

## 🎯 Project Objectives

- 📦 Understand the product catalogue size and composition.
- 🏷️ Compare products and pricing across brands.
- 🗂️ Analyze category and subcategory distribution.
- 💸 Compare listed prices with discounted prices.
- 📊 Identify products with higher absolute price differences and discount percentages.
- 🔎 Explore the report using interactive slicers and page navigation.

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query | Data loading and preparation |
| DAX | KPI and analytical measure creation |
| CSV dataset | Product catalogue source |

## 🗃️ Dataset Information

**Source file used:** `DMart.csv`

The dataset includes the following fields:

| Column | Description |
|---|---|
| `Name` | Product name |
| `Brand` | Product brand |
| `Price` | Listed/original price |
| `DiscountedPrice` | Discounted listed price |
| `Category` | Product category |
| `SubCategory` | Product subcategory |
| `Quantity` | Pack-size description |
| `Description` | Product description text |
| `BreadCrumbs` | Catalogue/category navigation text |

*The README documents the fields present in the supplied project dataset. Add the public dataset URL here if you have permission to share it.*

## 📄 Dashboard Pages

### 1. 🏠 Executive Overview
A high-level summary of the product catalogue.

**KPI cards**
- Total Products
- Total Brands
- Total Categories
- Average Price
- Average Discounted Price
- Average Discount %

**Visuals**
- Category-wise product distribution
- Top 10 brands by product count
- Category-wise average price comparison
- Product pack-size distribution

### 2. 🗂️ Category Analysis
Explores the catalogue across categories and subcategories.

**KPI cards**
- Total Categories
- Total Subcategories
- Total Products
- Average Price
- Average Discount %

**Visuals**
- Top 10 subcategories by product count
- Category-wise average price analysis
- Category-wise pack-size distribution
- Category-wise average discount %

### 3. 🏷️ Brand Analysis
Compares brand representation and pricing patterns.

**KPI cards**
- Total Brands
- Total Products
- Average Brand Price
- Average Discounted Price
- Average Discount %

**Visuals**
- Top 10 brands by product count
- Top 10 brands by average price
- Top 10 brands by average discount %
- Brand-wise price comparison

### 4. 💰 Pricing & Discount Analysis
Focuses on listed prices, discounted prices, and price differences.

**KPI cards**
- Average Original Price
- Average Discounted Price
- Average Discount %
- Highest Product Price
- Lowest Product Price
- Total Discount Amount

**Visuals**
- Top 10 products by discount amount
- Original vs. discounted price by category
- Category-wise average discount amount
- Top 10 products by discount percentage

### 5. 📦 Product & Quantity Analysis
Provides a closer look at product-level and pack-size patterns.

**KPI cards**
- Total Products
- Total Brands
- Total Subcategories
- Average Product Price
- Average Discount %

**Visuals**
- Product distribution by subcategory
- Top 10 products by average price
- Product distribution by pack size
- Subcategory-wise average price analysis

## 🔄 Dashboard Navigation Flow

```mermaid
flowchart TD
    A["🏠 Executive Overview"] --> B["🗂️ Category Analysis"]
    B --> C["🏷️ Brand Analysis"]
    C --> D["💰 Pricing & Discount Analysis"]
    D --> E["📦 Product & Quantity Analysis"]
    E -. "Previous Page" .-> D
    D -. "Previous Page" .-> C
    C -. "Previous Page" .-> B
    B -. "Previous Page" .-> A
```

## 🧭 Analysis Workflow

```mermaid
flowchart TD
    A["📁 DMart.csv"] --> B["🧹 Load & Prepare Data in Power Query"]
    B --> C["📐 Create DAX Measures"]
    C --> D["📊 Build KPI Cards and Charts"]
    D --> E["🎛️ Add Interactive Slicers"]
    E --> F["🔘 Add Clear Filters and Navigation"]
    F --> G["📈 Explore the Five Dashboard Pages"]
```

## 🧮 Key DAX Measures

> These measures use the model table name `DMart`. If your Power BI table has a different name, replace `'DMart'` with the exact table name in your model.

### Total Products
```dax
Total Products =
DISTINCTCOUNT('DMart'[Name])
```

### Total Brands
```dax
Total Brands =
DISTINCTCOUNT('DMart'[Brand])
```

### Total Categories
```dax
Total Categories =
DISTINCTCOUNT('DMart'[Category])
```

### Total Subcategories
```dax
Total Subcategories =
DISTINCTCOUNT('DMart'[SubCategory])
```

### Average Price
```dax
Average Price =
AVERAGE('DMart'[Price])
```

### Average Discounted Price
```dax
Average Discounted Price =
AVERAGE('DMart'[DiscountedPrice])
```

### Average Discount %
```dax
Average Discount % =
AVERAGEX(
    'DMart',
    DIVIDE(
        'DMart'[Price] - 'DMart'[DiscountedPrice],
        'DMart'[Price]
    )
)
```

### Highest Product Price
```dax
Highest Product Price =
MAX('DMart'[Price])
```

### Lowest Product Price
```dax
Lowest Product Price =
MIN('DMart'[Price])
```

### Average Discount Amount
```dax
Average Discount Amount =
AVERAGEX(
    'DMart',
    'DMart'[Price] - 'DMart'[DiscountedPrice]
)
```

### Total Discount Amount
```dax
Total Discount Amount =
SUMX(
    'DMart',
    'DMart'[Price] - 'DMart'[DiscountedPrice]
)
```

### 📌 Measure Interpretation
- Format `Average Discount %` as **Percentage**.
- Format price and amount measures as **Currency (₹)**, where appropriate.
- `Total Discount Amount` is the sum of listed-price minus discounted-price differences across dataset rows. It is a **catalogue price-gap total**, not verified customer savings or realized sales discounts.
- `Average Discount Amount` is the average row-level listed-price difference.
- Product counts are based on distinct product names; if product names are not unique identifiers, this measure may not equal a unique SKU count.

## 🎛️ Interactivity & Navigation

- Category, SubCategory, Brand, and Quantity slicers are used across relevant report pages.
- Clear All Filters buttons use bookmarks to restore the intended default filter state.
- Page navigation buttons allow users to move between report pages.
- The report includes Previous Page and Next Page navigation where applicable.

## 💡 Key Insights This Dashboard Can Help Explore

- Which categories and subcategories contain more catalogue entries?
- Which brands have the largest product representation?
- How do average listed and discounted prices differ by category?
- Which products show the largest listed-price differences?
- Which pack sizes appear most frequently in the catalogue?
- How do discount percentages vary across categories and brands?

*Actual findings should be written here after reviewing the report's displayed results. No numeric findings are assumed in this README.*

## 🚀 How to Use

1. Open the `.pbix` file in **Power BI Desktop**.
2. Allow the report and data model to load.
3. Use slicers to filter by category, subcategory, brand, or pack size.
4. Navigate through the five report pages using the page buttons.
5. Use **Clear All Filters** to return to the saved default view.
6. Hover over visuals to inspect available tooltips and values.

## ⚠️ Data & Interpretation Limitations

- No transaction-level sales or revenue fields are available in this dataset.
- No customer or order information is available.
- No stock-on-hand or inventory quantity field is available.
- No transaction date is available for time-series sales analysis.
- `Quantity` is a pack-size label, not a measure of inventory quantity.
- A price difference between `Price` and `DiscountedPrice` should not be described as actual customer savings without transaction evidence.

## 👨‍💻 Author

**Armin Khareghat**

*Power BI Dashboard Project*

---

⭐ If you find this project useful, feel free to explore the report and share feedback.
