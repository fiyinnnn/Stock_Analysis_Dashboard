
# 📈 Stock Analysis Dashboard in Excel

### Final Dashboard
<img width="1323" height="439" alt="Screenshot 2025-11-18 093004" src="https://github.com/user-attachments/assets/6a21d019-f130-4b2e-b322-e04ba6b251bc" />
<img width="1250" height="367" alt="Screenshot 2025-11-18 093229" src="https://github.com/user-attachments/assets/05949900-9b81-4f85-9b89-83110cf84151" />

### Raw Dataset Structure
<img width="577" height="511" alt="image" src="https://github.com/user-attachments/assets/696670df-abda-4c94-93d4-49d6e2e28687" />

### Pivot Table Example
<img width="552" height="414" alt="image" src="https://github.com/user-attachments/assets/4d40768c-c24e-4796-86f4-e40ab939bf69" />


---

# 📁 1. PROJECT SETUP

## Step 1: Prepare Your Workbook

1. Open **Excel → Blank Workbook**  
2. Create and rename your sheets:

```

Summary_and_Correlation
KPI's
Trend_Line_Chart
Moving_Average_Chart
Volume_Comparison
Performance_Comparison
Open_VS_Close
Dashboard

```

---

## Step 2: Insert Your Dataset

1. Go to **Data → Get Data**  
2. Load your stock dataset into a sheet called **Stock_Raw_Data**  
3. Confirm these column headers:

* Date  
* Stock Name  
* Open  
* Close  
* High  
* Low  
* Volume  

---

## Step 3: Convert to Table

* Select the dataset → **CTRL + T**  
* Name the table: **StocksData**

---

# 📊 2. ANALYSIS & PIVOT TABLE CREATION

Each sheet contains a pivot table for a specific insight.

---

## A. Open vs Close Analysis

**Goal:** Compare opening and closing prices  
**Sheet:** `Open_VS_Close`

### Steps

1. Insert → Pivot Table  
2. Rows: **Date**  
3. Values: **Average of Open**, **Average of Close**  
4. Insert **Line Chart / Column Chart**

<img width="1348" height="513" alt="image" src="https://github.com/user-attachments/assets/ef99dc7c-f286-497a-8af9-b44ca162c3ab" />

---

## B. Volume Comparison

**Goal:** Compare trading volumes across dates  
**Sheet:** `Volume_Comparison`

### Steps

1. Insert Pivot  
2. Rows: **Date**  
3. Values: **Sum of Volume**  
4. Insert **Bar Chart**
<img width="1348" height="500" alt="image" src="https://github.com/user-attachments/assets/4088daa2-d000-471d-af37-433fadc0fde2" />


---

## C. Trend Line Chart

**Goal:** Visualize stock price movement over time  
**Sheet:** `Trend_Line_Chart`

### Steps

1. Insert Pivot  
2. Rows: **Date**  
3. Values: **Average Close**  
4. Insert **Line Chart**

<img width="1360" height="506" alt="image" src="https://github.com/user-attachments/assets/76bef618-9da4-4be2-8686-2bd9ab863b2f" />

---

## D. Moving Average (7-Day)

**Goal:** Smooth short-term price fluctuations  
**Sheet:** `Moving_Average_Chart`

### Steps

1. Add new column: **Moving Average (7-Day)**  
2. Formula:

```

=AVERAGE(OFFSET([@Close],-6,0,7))

```

3. Insert **Line Chart**
<img width="1341" height="480" alt="image" src="https://github.com/user-attachments/assets/22a62760-a928-4faf-a001-688c3245f2e8" />

---

## E. Performance Comparison

**Goal:** Compare 2 or more stocks  
**Sheet:** `Performance_Comparison`

### Steps

1. Create Pivot  
2. Rows: **Date**  
3. Columns: **Stock Name**  
4. Values: **Average Close**  
5. Insert Column Chart
<img width="1346" height="508" alt="image" src="https://github.com/user-attachments/assets/620cc24c-d979-46ec-80f6-5e0337e1460e" />

---

## F. Correlation Heatmap

**Goal:** Measure relationship between multiple stocks  
**Sheet:** `Summary_and_Correlation`

### Steps

1. Create table with closing prices of each stock  
2. Use formula:

```

=CORREL(B2:B100, C2:C100)

```

3. Highlight the matrix  
4. Apply **Conditional Formatting → Color Scale**
<img width="543" height="235" alt="image" src="https://github.com/user-attachments/assets/233286aa-ade6-4779-8a3b-72247c6e31da" />


---

# 📊 2.5 KPI CARDS

**Goal:** Show key insights at a glance  
**Sheet:** `KPI's`

### Common KPIs

* Average Close Price  
* Highest High  
* Lowest Low  
* Total Volume  
* % Price Change  

### Example Formulas

**Average Close**

```

=AVERAGE(StocksData[Close])

```

**Highest High**

```

=MAX(StocksData[High])

```

**Lowest Low**

```

=MIN(StocksData[Low])

```

**Total Volume**

```

=SUM(StocksData[Volume])

```

**% Change**

```

=([Last Close] - [First Close])/[First Close]

```
<img width="737" height="227" alt="image" src="https://github.com/user-attachments/assets/167995cf-1cdf-4fe5-8153-d8b853adad5a" />

---

# 📌 3. BUILDING THE FINAL DASHBOARD

All visuals are assembled in the sheet: **Dashboard**

---

## Step 1: Layout Setup

* Insert rectangles for layout grouping  
* Use clean colors (blue/grey/white theme recommended)  
* Add a title:

```

STOCK MARKET ANALYSIS DASHBOARD

```

---

## Step 2: Add All Charts

Copy charts from analysis sheets:

* Open vs Close  
* Trend Line  
* Moving Average  
* Volume  
* Performance Comparison  
* Correlation Heatmap  

<img width="1323" height="439" alt="Screenshot 2025-11-18 093004" src="https://github.com/user-attachments/assets/80d28c14-04f6-41ac-9d93-bf48e782c0a3" />
<img width="1250" height="367" alt="Screenshot 2025-11-18 093229" src="https://github.com/user-attachments/assets/c160a904-3743-4bf3-b3b6-9af2a7ca2da9" />

---

## Step 3: Add KPI Cards

How to build:

1. Insert → **Shape (Rectangle)**  
2. Type the text  
3. Link number to KPI cell  
4. Format with bold fonts  
<img width="1361" height="132" alt="Screenshot 2025-11-26 072257" src="https://github.com/user-attachments/assets/b2ec44b6-b339-4252-a109-83f92dcd7514" />

---

## Step 4: Dashboard Polishing

* Remove gridlines  
* Align chart borders  
* Use consistent spacing  
* Apply clean legends  

# 🎉 DONE!

Your **Stock Analysis Excel Dashboard** is complete, ready to use, and ready to publish on GitHub.
```
