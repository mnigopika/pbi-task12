
<div align="center">

# 🚗 Automobile Data Analysis dashboard

### From raw automobile data to meaningful insights


</div>



------------------------------------------------------------------------

## 📌 Project Overview

The **Automobile Data Analysis Dashboard** is an interactive Power BI
project designed to explore and understand a collection of automobile
records. It presents vehicle information through visual summaries and
comparisons, helping users examine how automobile brands, vehicle types,
fuel choices, and technical specifications relate to pricing and
performance.

The dashboard brings important measures and vehicle attributes together
in one place, making the dataset easier to explore and interpret.

## 🎯 Project Objectives

-   Analyze automobile data across different manufacturers.
-   Compare average vehicle prices by brand.
-   Explore vehicle body styles, fuel types, and drive-wheel
    configurations.
-   Examine key technical specifications such as horsepower and engine
    size.
-   Understand highway fuel-efficiency figures across the available
    records.
-   Present the analysis in an interactive and easy-to-understand
    dashboard.

## 📊 Dashboard Highlights

The report includes KPI cards, category-based visuals, brand
comparisons, and a detailed vehicle data view.
<img width="976" height="542" alt="Screenshot 2026-12-04 154412" src="https://github.com/user-attachments/assets/d6c2e00b-1510-4248-bbca-aeef3b5e5071" />

### Key Performance Indicators

  KPI                       Description
  ------------------------- -------------------------------------
  **Average Price**         Average listed price of automobiles
  **Average Horsepower**    Average engine horsepower
  **Average Engine Size**   Average engine displacement/size
  **Average Highway MPG**   Average highway miles per gallon

### Visual Analysis

-   **Automobile by Make:** Explore the distribution of records across
    manufacturers.
-   **Body Style Analysis:** Compare vehicle categories such as sedan,
    hatchback, wagon, hardtop, and convertible.
-   **Fuel Type Analysis:** Examine the representation of gas and diesel
    vehicles.
-   **Drive-Wheel Analysis:** Compare front-wheel drive, rear-wheel
    drive, and four-wheel drive vehicles.
-   **Average Price by Make:** Compare average automobile prices across
    manufacturers.
-   **Vehicle Details:** Review individual vehicle attributes, including
    engine size, horsepower, and price.

## 🗂️ Dataset

The project uses an automobile dataset containing **205 records and 26
columns**.

The dataset includes the following information:

  -----------------------------------------------------------------------
  Category                            Example fields
  ----------------------------------- -----------------------------------
  Vehicle identification              Make, symboling

  Vehicle design                      Body style, number of doors,
                                      length, width, height, wheelbase

  Engine specifications               Engine type, engine size, number of
                                      cylinders, horsepower, bore, stroke

  Fuel information                    Fuel type, aspiration, fuel system

  Performance                         City MPG, highway MPG, peak RPM

  Pricing and weight                  Price, curb weight, normalized
                                      losses
  -----------------------------------------------------------------------

**Note:** The source CSV contains `?` markers in some fields, including
normalized losses and price. These represent missing or unavailable
values in the source data. The report uses a cleaned model named
`Automobile_clean`; check the Power Query steps in the PBIX file for the
exact cleaning rules applied.

## 🛠️ Tools & Technologies

-   **Microsoft Power BI Desktop** -- Dashboard development and data
    visualization
-   **Power Query** -- Data preparation and transformation
-   **DAX** -- Measures and KPI calculations
-   **CSV** -- Source dataset

## 🔍 Analysis Workflow

1.  **Data import:** Load the automobile CSV dataset into Power BI.
2.  **Data preparation:** Prepare the data for analysis and use the
    cleaned `Automobile_clean` model in the report.
3.  **Measure creation:** Use average measures for price, horsepower,
    engine size, and highway MPG.
4.  **Visualization:** Build KPI cards, category breakdowns, brand
    comparisons, and a vehicle details view.
5.  **Exploration:** Use the report visuals and available interactions
    to explore automobile characteristics.

## 🚀 How to View the Dashboard

1.  Download and install [Microsoft Power BI
    Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
2.  Clone or download this repository.
3.  Open `automobile.pbix` using Power BI Desktop.
4.  If Power BI asks for the source file, select the automobile CSV
    included in the repository and verify the data source settings.
5.  Explore the report using its visuals and filters.
<img width="970" height="547" alt="Screenshot 2026-12-04 154503" src="https://github.com/user-attachments/assets/2a861f4e-8d51-4ad2-b3e6-9b933599c603" />

## 📁 Project Structure

``` text
Automobile-Data-Analysis/
│
├── automobile.pbix
├── Automobile_data - Automobile_data.csv
└── README.md
```

## 💡 What This Project Demonstrates

-   Working with a real-world tabular dataset
-   Preparing data for reporting and analysis
-   Creating KPI measures in Power BI
-   Designing interactive data visualizations
-   Comparing categories and identifying patterns in automobile data
-   Presenting analytical information in a clear dashboard

## 👩‍💻 Author

**Gopika**

MCA Student \| Aspiring Data Analyst

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}Turning automobile data into meaningful insights with
Power BI. 🚘`</strong>`{=html}
```{=html}
</p>
```
