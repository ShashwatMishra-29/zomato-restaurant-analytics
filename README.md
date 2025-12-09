# Zomato Restaurant Analytics Dashboard (Power BI)

A clean and insightful Power BI dashboard analyzing Zomato-style restaurant data across cities, cuisines, pricing tiers, ratings, and delivery availability.  
This project showcases end-to-end data cleaning, modeling, visualization, and business insight generation for real-world decision-making.

---

## 📁 Project Structure

zomato-restaurant-analytics/
├─ data/
│ └─ ott_userbase.csv
├─ powerbi/
│ └─ zomato_dashboard.pbix
├─ exports/
│ ├─ overview.png
│ ├─ funnel.png
│ └─ ratings.png
├─ scripts/
│ └─ clean_data.py
├─ README.md
├─ LICENSE
└─ .gitignore

yaml
Copy code
---

## 📊 Dashboard Preview

### **Full Dashboard**
![Overview](exports/overview.png)

### **Top 5 Cuisines (Funnel Chart)**
![Funnel](exports/funnel.png)

### **Rating Distribution**
![Ratings](exports/ratings.png)

---

## 🔍 Key Insights

- **City Concentration:**  
  New Delhi, Gurgaon, and Noida dominate restaurant availability, making up the majority of listings.

- **Cuisine Popularity:**  
  North Indian, Chinese, and Fast Food are the most served cuisines. These account for most of the market demand.

- **Pricing Tiers:**  
  Most restaurants fall under *Budget* and *Mid Range* categories. Premium restaurants are less common.

- **Ratings Distribution:**  
  Majority of restaurants have *Good* to *Very Good* ratings. Poor ratings form a small segment.

- **Delivery Availability:**  
  A large share of restaurants offer *Online Delivery* and *Delivering Now*, indicating high digital adoption.

---

## 🛠 Tools & Technologies Used

- **Power BI Desktop**
- Power Query (ETL)
- DAX for KPI creation
- Python (optional data cleaning script)
- CSV data preprocessing
- Git & GitHub for version control

---

## 🚀 Features Implemented

### ✔ Executive Summary KPIs  
- Total restaurants  
- Average cost for two  
- Delivery availability metrics  

### ✔ Top-N Visuals  
- Top 10 Cities by restaurant count  
- Top 5 Cuisines (Funnel Chart)

### ✔ Distribution Analysis  
- Ratings categories  
- Price tiers  
- Cuisine spread  

### ✔ Interactive Filters  
- Online Delivery  
- Delivering Now  
- Price Category  
- City  

---

## 🧼 Data Cleaning (Power Query + Python)

Dataset preprocessing includes:

- Removing duplicates  
- Trimming inconsistent strings  
- Normalizing cuisine names  
- Mapping price ranges → price categories  
- Cleaning rating text & rating color fields  
- Standardizing null values  

Optional Python script exists in `scripts/clean_data.py`.

---

## ▶ How to Run the Dashboard

1. Download or clone this repository.
2. Open `powerbi/zomato_dashboard.pbix` in **Power BI Desktop**.
3. If the data source shows an error, go to:  
   **Home → Transform Data → Data Source Settings → Change Source**  
   and point it to `data/ott_userbase.csv`.

---

## 📝 License

This project is released under the **MIT License**.  
Refer to the LICENSE file for details.

---

## ✨ Author

**Shashwat Mishra**  
Feel free to connect or reach out for collaboration or internship opportunities!
