
# 📱 Mobile Sales Analytics Dashboard — Power BI
Interactive Power BI dashboard for mobile sales analysis with DAX time intelligence, MTD/QTD/YTD, YoY comparison, product, payment, geographic and customer-rating analysis.

## 📌 Project Overview

The **Mobile Sales Analytics Dashboard** is an interactive Business Intelligence project developed using **Microsoft Power BI**.

The project transforms mobile sales data into an interactive dashboard that helps analyze:

* 💰 Total Sales
* 📦 Total Quantity
* 🧾 Total Transactions
* 💵 Average Price
* 📱 Mobile Brands
* 📲 Mobile Models
* 💳 Payment Methods
* 📍 Geographic Sales
* ⭐ Customer Rating Status
* 📅 Monthly and Daily Sales
* 📊 MTD / QTD / YTD Performance
* 📈 Same Period Last Year Analysis

The main goal is to convert raw sales data into meaningful business insights that can support **data-driven decision-making**.

---

# 🎯 Business Problem

Mobile sales businesses generate large amounts of transaction data across different products, brands, locations, payment methods and time periods.

Analyzing this information manually using raw tables can make it difficult to understand:

* Which products are performing well
* Which brands generate more sales
* Where sales are occurring
* Which payment methods customers prefer
* How sales change over time
* Whether current performance is better than the previous year

This project solves this problem by providing a **centralized interactive Power BI dashboard**.

---

# 💡 Project Objective

The main objectives of this project are:

1. Monitor overall mobile sales performance.
2. Analyze sales by brand and mobile model.
3. Track total quantity and transactions.
4. Analyze average mobile prices.
5. Understand customer payment preferences.
6. Analyze geographic sales activity.
7. Analyze customer rating status.
8. Track daily and monthly sales trends.
9. Calculate MTD, QTD and YTD performance.
10. Compare current sales with the same period from the previous year.

---

# 🛠️ Tools & Technologies

| Technology            | Purpose                                  |
| --------------------- | ---------------------------------------- |
| 📊 Microsoft Power BI | Dashboard and visualization              |
| 🔄 Power Query        | Data cleaning and transformation         |
| 🧮 DAX                | Measures and calculations                |
| 🗂️ Data Modeling     | Organizing data for analysis             |
| 📈 Data Visualization | Business reporting                       |
| 📅 Time Intelligence  | MTD, QTD, YTD and previous-year analysis |

---

# 📊 Dashboard Overview

The project contains **three analytical dashboard pages**.

---

## 1️⃣ Mobile Sales Overview

The first page provides an overall view of mobile sales performance.

### Key KPIs

| KPI                  | Value / Purpose              |
| -------------------- | ---------------------------- |
| 💰 Total Sales       | Overall sales generated      |
| 💵 Average Price     | Average mobile selling price |
| 🧾 Total Transaction | Number of transactions       |
| 📦 Total Quantity    | Total units sold             |

In the all-data view, the dashboard shows approximately:

* **₹769M Total Sales**
* **40K Average Price**
* **4K Transactions**
* **19K Total Quantity**

### Main Analysis

The dashboard includes:

* Brand analysis
* Mobile model analysis
* Payment method analysis
* Geographic sales analysis
* Customer rating analysis
* Daily/monthly quantity trends
* Interactive filters

### Filters

Users can interact with:

* Payment Method
* Mobile Model
* Brand
* Month
* Year


# 2️⃣ MTD / QTD / YTD Analysis

The second dashboard page focuses on **time-intelligence analysis**.

It provides:

### MTD — Month-to-Date

Measures cumulative sales from the beginning of the current month up to the selected date.

### QTD — Quarter-to-Date

Measures cumulative sales from the beginning of the current quarter.

### YTD — Year-to-Date

Measures cumulative sales from the beginning of the current year.

### Why is this useful?

These calculations help a business monitor:

* Current monthly performance
* Current quarterly performance
* Current yearly performance
* Cumulative sales progress


# 3️⃣ Same Period Last Year Analysis

The third page focuses on **year-over-year performance analysis**.

The dashboard compares:

```text
Current Sales
      VS
Same Period Last Year
```

The comparison can be analyzed by:

* Year
* Quarter
* Month
* Day

For the displayed 2023 April example:

```text
Current Sales       ≈ ₹21.43M
Same Period LY      ≈ ₹19.32M
```

This allows the business to evaluate whether sales performance has improved or declined compared with the corresponding previous period.


# 🧮 DAX & Time Intelligence

DAX was used to create analytical measures and time-based calculations.

Important measures include:

* Total Sales
* Average Price
* Total Transaction
* Total Quantity
* MTD Sales
* QTD Sales
* YTD Sales
* Same Period Last Year
* Sales Growth %

Example:

```DAX
Total Sales =
SUM(Sales[Total_Sales])
```

```DAX
Average Price =
AVERAGE(Sales[Price])
```

```DAX
Total Quantity =
SUM(Sales[Quantity])
```

```DAX
Total Transaction =
DISTINCTCOUNT(Sales[Transaction_ID])
```

### MTD

```DAX
MTD Sales =
TOTALMTD(
    [Total Sales],
    'Date'[Date]
)
```

### QTD

```DAX
QTD Sales =
TOTALQTD(
    [Total Sales],
    'Date'[Date]
)
```

### YTD

```DAX
YTD Sales =
TOTALYTD(
    [Total Sales],
    'Date'[Date]
)
```

### Same Period Last Year

```DAX
Same Period Last Year =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('Date'[Date])
)
```

### Sales Growth %

```DAX
Sales Growth % =
DIVIDE(
    [Total Sales] - [Same Period Last Year],
    [Same Period Last Year],
    0
)
```

# 🔄 Data Preparation

The project uses Power Query for data preparation and transformation.

Typical preparation activities include:

* Data type validation
* Date formatting
* Missing-value checks
* Duplicate checks
* Column transformation
* Data validation
* Preparing fields for analysis

The final repository should document only the transformations actually performed in the Power BI file.

---

# 🗂️ Data Modeling

The Power BI model supports:

* Date-based analysis
* Sales calculations
* Product analysis
* Brand analysis
* Payment analysis
* Geographic analysis
* Time intelligence

A properly structured model allows DAX measures and filters to work consistently across the dashboard.

---

# 🔍 Business Insights

The dashboard enables users to identify:

### 📱 Product Performance

Analyze which mobile brands and models contribute more to sales.

### 💳 Payment Behavior

Compare transactions across:

* UPI
* Debit Card
* Credit Card
* Cash

### 📍 Geographic Performance

Analyze sales activity across different cities.

### ⭐ Customer Ratings

Analyze the distribution of:

* Good
* Average
* Poor

rating status.

### 📅 Time Trends

Analyze sales and quantity by:

* Day
* Month
* Quarter
* Year

### 📈 Year-over-Year Performance

Compare current sales against the same period of the previous year.

---

# 📈 Key Business Questions Answered

This dashboard helps answer:

| Business Question                            | Dashboard Analysis    |
| -------------------------------------------- | --------------------- |
| What are total sales?                        | KPI                   |
| How many units were sold?                    | Total Quantity        |
| How many transactions occurred?              | Total Transaction     |
| What is the average price?                   | Average Price         |
| Which brands perform better?                 | Brand Analysis        |
| Which models perform better?                 | Mobile Model Analysis |
| Which payment method is preferred?           | Payment Analysis      |
| Where are sales occurring?                   | Map                   |
| How are customers rating products?           | Rating Analysis       |
| How are sales changing over time?            | Trend Analysis        |
| What are current MTD/QTD/YTD sales?          | Time Intelligence     |
| How does performance compare with last year? | Same Period Last Year |

---

# 📁 Project Structure

```text
mobile-sales-powerbi-analytics/
│
├── README.md
│
├── PowerBI/
│   └── Mobile_Sales_Dashboard.pbix
│
├── Screenshots/
│   ├── 01-mobile-sales-overview.png
│   ├── 02-mtd-qtd-ytd-analysis.png
│   └── 03-same-period-last-year.png
│
├── Documentation/
│   └── Mobile_Sales_PowerBI_Project_Documentation.pdf
│
└── Dataset/
    └── mobile_sales.csv
```

---

# 🚀 How to Use

### Step 1 — Download the repository

```bash
git clone https://github.com/YOUR_USERNAME/mobile-sales-powerbi-analytics.git
```

### Step 2 — Open the Power BI file

Navigate to:

```text
PowerBI/
└── Mobile_Sales_Dashboard.pbix
```

Open the file using **Microsoft Power BI Desktop**.

### Step 3 — Update the data source

If the dataset path is different on your computer:

1. Open Power BI Desktop.
2. Go to **Transform Data**.
3. Open **Data Source Settings**.
4. Update the source path if required.
5. Refresh the data.

### Step 4 — Explore the dashboard

Use the available:

* Slicers
* Filters
* Charts
* Tables
* Maps
* KPI cards

to explore the sales data.

---

# 📚 Documentation

Detailed technical documentation is available here:

**[Project Documentation](Documentation/Mobile_Sales_PowerBI_Project_Documentation.pdf)**

It includes:

* Project overview
* Business problem
* Objectives
* Dashboard explanation
* KPIs
* Time intelligence
* DAX
* Business impact
* Project structure

# 🎯 Skills Demonstrated

This project demonstrates practical skills in:

### Power BI

* Dashboard Design
* Interactive Reports
* Slicers
* KPI Cards
* Tables
* Charts
* Maps
* Filters

### DAX

* Aggregation
* CALCULATE
* DIVIDE
* Time Intelligence
* MTD
* QTD
* YTD
* Same Period Last Year
* Growth Analysis

### Data Analytics

* Sales Analysis
* Product Analysis
* Customer Analysis
* Geographic Analysis
* Payment Analysis
* Trend Analysis
* Business Intelligence

---

# 💼 Business Impact

The dashboard provides a centralized view of mobile sales performance and reduces the effort required to manually analyze raw transaction data.

It can help sales and business teams:

* Monitor performance
* Identify sales trends
* Compare products
* Understand payment preferences
* Analyze geographic performance
* Track cumulative sales
* Compare year-over-year performance
* Support data-driven decisions

---

# 📌 Future Improvements

Potential future enhancements include:

* 📊 Sales forecasting
* 🤖 AI-powered sales insights
* 📈 Automated anomaly detection
* 🔮 Predictive sales analysis
* 👥 Customer segmentation
* 📱 Power BI Service deployment
* 🔄 Automated data refresh
* 📧 Automated management reports

---

# 🧠 What I Learned

Through this project, I practiced:

* Building an end-to-end Power BI dashboard
* Preparing data for analysis
* Creating DAX measures
* Working with time intelligence
* Designing interactive reports
* Creating business-focused visualizations
* Comparing current and previous-year performance
* Presenting data in a decision-oriented format

---

# 👨‍💻 Author

## Rishu Kumar Nayak

**Aspiring Data Analyst | Data Science Student**

### Skills

`Python` `SQL` `Power BI` `DAX` `Excel` `Machine Learning` `GenAI`

---

## ⭐ If you find this project useful

Feel free to explore the repository and connect with me on GitHub.

---

### 📌 Project Status

**Completed — Portfolio Project**

**Primary Tool:** Microsoft Power BI
**Project Type:** Business Intelligence / Data Analytics
**Domain:** Mobile Sales Analytics
