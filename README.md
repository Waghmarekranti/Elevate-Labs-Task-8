# Sales Dashbord

1. Data Cleaning (Python + Pandas)
✅ Python Code for Cleaning
import pandas as pd

# Load Dataset
df = pd.read_csv("Superstore_Sales.csv")

# -------------------------------
# 1. Remove duplicates
# -------------------------------
df = df.drop_duplicates()

# -------------------------------
# 2. Handle missing values
# -------------------------------
df = df.dropna(subset=['Sales', 'Profit'])
df['Category'] = df['Category'].fillna("Unknown")

# -------------------------------
# 3. Convert Order Date to datetime
# -------------------------------
df['Order Date'] = pd.to_datetime(df['Order Date'], errors='coerce')

# -------------------------------
# 4. Create Month-Year column
# -------------------------------
df['Month-Year'] = df['Order Date'].dt.strftime("%b-%Y")

# -------------------------------
# 5. Format values
# -------------------------------
df['Sales'] = df['Sales'].astype(float)
df['Profit'] = df['Profit'].astype(float)

# Save Clean File
df.to_csv("Superstore_Sales_Cleaned.csv", index=False)

df.head()

📊 2. Power BI Dashboard (Step-by-Step Guide)
Step 1: Import Data

Power BI → Home → Get Data → Text/CSV

Load Superstore_Sales_Cleaned.csv

Step 2: Convert Order Date → Month-Year

Select Order Date

Column Tools → Format → MMM-YYYY

OR via Power Query:

= Date.ToText([Order Date], "MMM-yyyy")

Step 3: Add Visuals
▶ Line Chart — Sales Over Months

Axis → Month-Year

Values → Sales

▶ Bar Chart — Sales by Region

Axis → Region

Values → Sales

▶ Donut Chart — Sales by Category

Legend → Category

Values → Sales

Step 4: Add a Slicer

Choose Region or Category

Step 5: Apply Colors

Highlight highest sales → Green

Use soft colors for low-performance regions

Use a clean 3-color palette for categories

🔍 3. Insights (Add in Text File / Slide)
📌 Insight 1

West region generated the highest sales in Q3.

📌 Insight 2

Technology category contributed the most to total sales.

📌 Insight 3

Furniture category shows low profit margins compared to sales.

📌 Insight 4

Sales increase during the festival season (Oct–Dec).

📦 4. Deliverables (For Submission)

✔ Cleaned dataset → Superstore_Sales_Cleaned.csv
✔ Dashboard screenshot or PDF → Dashboard.pdf
✔ Insights file → Insights.txt
✔ README file → README.md

📂 Suggested Project Folder Structure
📁 Sales_Dashboard_Project
│── 📄 README.md
│── 📄 Superstore_Sales.csv
│── 📄 Superstore_Sales_Cleaned.csv
│── 📄 data_cleaning.py
│── 📄 Insights.txt
│── 📄 Dashboard.pdf / Screenshot.png

🚀 Final Notes

This project demonstrates the complete workflow:

Cleaning raw data in Python

Preparing Month-Year format

Creating a professional Power BI dashboard

Generating insights for decision-making
