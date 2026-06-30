<img width="212" height="212" alt="logo" src="https://github.com/user-attachments/assets/e9b2db24-18ac-4eaf-83ee-58253fec7f5c" />

# Online Retail II - Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on exploring and analyzing the transaction patterns of a UK-based online retail company. The goal of this analysis is to provide basic business insights regarding customer purchases, top-selling products, and regional sales trends before the company invests in building a product recommendation system.

The analysis covers a real transaction dataset containing orders placed between 2009 and 2011.

---

## Baseline Dataset Structure
Upon loading the raw data, the structural characteristics of the dataset were identified:
* **Total Transactions (Rows):** 525,461
* **Total Attributes (Columns):** 8
* **Feature Variables:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`, and `Country`.
* **Data Properties:** The `InvoiceDate` column was successfully parsed into a datetime format, while the `Customer ID` feature was loaded as a floating-point number due to missing values.

---

## Data Quality Observations
In line with the project's strict constraint to keep all data intact at this stage, data issues were noted but not removed:

* **Missing Values:** * `Customer ID`: 107,927 entries are missing (20.54% of the dataset). This represents a major data challenge, as identifying individual customers is essential for user-based recommendation algorithms.
  * `Description`: 2,928 entries are missing (0.56%).
* **Duplicate Rows:** A total of 6,865 duplicate entries (1.31%) exist within the dataset.
* **Cancellations & Returns:** Active returns are present in the transaction log, marked by negative numbers in the `Quantity` column and invoices starting with a "C".

---

## Core Analytics & Key Findings


### 1. Top 10 Best-Selling Products
To identify the true top-performing items, product returns and cancellations were isolated from the calculation.
* **By Volume:** The top three items sold by quantity are *WHITE HANGING HEART T-LIGHT HOLDER* (ranking 1st), followed closely by *WORLD WAR 2 GLIDERS ASSTD DESIGNS* (2nd), and *BROCADE RING PURSE* (3rd). 
* **By Revenue:** The absolute highest revenue generator is *Manual* (1st), which is a non-product administrative adjustment code. The actual highest-earning physical product is *REGENCY CAKESTAND 3 TIER*, which sits in the 2nd spot, followed by *WHITE HANGING HEART T-LIGHT HOLDER* in 3rd. Other service fees like *DOTCOM POSTAGE* (4th) and regular *POSTAGE* (9th) also heavily clutter this top revenue list.
* *Why this matters:* The clear split between high-volume items and high-revenue items highlights that what sells the most does not always make the most money. More importantly, we must remove administrative entries like manual adjustments and postage fees before training any recommendation system so they do not distort our product suggestions.
<img width="1480" height="635" alt="Screenshot (4075)" src="https://github.com/user-attachments/assets/3a808bdd-fc20-4b62-9572-236524d3179b" />


### 2. Country Performance
* **Geographic Focus:** The business is heavily centralized within its domestic market. The United Kingdom alone accounts for **85.83%** of the entire successful revenue stream.
* **International Footprint:** EIRE (Ireland), the Netherlands, and Germany lead the international sales list but represent minor fractions of total revenue compared to the UK.
<img width="1451" height="704" alt="Screenshot (4077)" src="https://github.com/user-attachments/assets/6b46ecca-b755-4dec-b853-5b83feb04e1a" />


### 3. Monthly Revenue Trends
* **High Seasonality:** Tracking the month-over-month revenue revealed steady growth throughout the fall season, peaking aggressively in **November 2010** at over £1.4M. 
* **Post-Holiday Drop:** Revenue drops steeply in December, mirroring standard wholesale holiday ordering cutoff dates.
<img width="1476" height="605" alt="Screenshot (4078)" src="https://github.com/user-attachments/assets/5f3792c8-ec47-4bb9-bcb2-26803dd153fd" />


### 4. Correlation & Outliers
* **Pricing/Quantity Independence:** The correlation between `Price` and `Quantity` is essentially zero (-0.002), indicating that the unit price doesn't linearly drive order sizes in this raw log.
* **Outliers:** Box plots highlighted extreme transactional values, with individual order quantities scaling to 20,000 units and select item price points reaching over £20,000.
<img width="1152" height="741" alt="Screenshot (4079)" src="https://github.com/user-attachments/assets/94858d21-a89c-4eb0-b286-767c35499da6" />
<img width="1450" height="509" alt="Screenshot (4080)" src="https://github.com/user-attachments/assets/a353acd2-c223-4bc7-8ef2-bde6dc21911e" />

---

## 5 Core Business Takeaways
1. **Severe Geographic Risk:** With over 85% of sales tied to the UK, any upcoming recommendation engine will naturally reflect UK consumer behavior unless the data is specifically split or filtered by region.
2. **Heavy Holiday Reliance:** The business experiences an immense spike in late Q3 and Q4. Inventory management and product suggestion algorithms must heavily factor in seasonality to remain effective.
3. **Identity Data Constraints:** Losing over 20% of customer IDs means alternative tracking methods (such as session-based or content-based filtering) will be required for non-logged-in traffic.
4. **Data Noise:** Non-product items like manual entries and postage costs inflate gross revenue calculations and should be extracted during data preparation.
5. **Pre-Modeling Prep Required:** The massive outliers and high volume of duplicates highlight that a formal data cleaning phase is an absolute pre-requisite before any machine learning takes place.
