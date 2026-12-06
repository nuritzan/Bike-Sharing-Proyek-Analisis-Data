# 🚲 Bike Sharing Data Analysis

An end-to-end exploratory data analysis project using the **Bike Sharing Dataset** from Kaggle.  
This project aims to understand **user behavior** and identify **key factors influencing bike rental demand** based on season, weather, and working days.  
It also demonstrates data cleaning, transformation, visualization, and dashboard development using Python.

---

## 🧩 1. Problem Statement
Urban bike-sharing systems experience fluctuating demand influenced by weather, season, and commuting patterns.  
Understanding these factors is essential for improving **bike availability**, **resource allocation**, and **urban mobility planning**.

---

## 🎯 2. Objectives
- Explore patterns and correlations that affect bike rental usage.  
- Perform data cleaning, transformation, and exploratory data analysis (EDA).  
- Visualize insights through interactive charts and dashboards.  
- Provide data-driven insights that can support better decision-making for transportation planning.

---

## 🧠 3. Dataset & Scope
- **Source:** [Kaggle - Bike Sharing Dataset](https://www.kaggle.com/datasets/lakshmi25npathi/bike-sharing-dataset)
- **Period:** 2011–2012
- **Tables:** 17,379 hourly observations in `hour.csv` and 731 daily observations in `day.csv`. These describe the same period at different levels of detail.
- **Variables:** Rental counts, season, weather, day of the week, and working-day status. 
- **Preprocessing:** Handled missing values, normalized numeric features, and converted date/time columns.

---

## ⚙️ 4. Methodology
1. **Data Import & Cleaning:** Loaded dataset, removed duplicates, handled missing values.  
2. **Feature Engineering:** Created new features for seasonal and hourly patterns.  
3. **EDA (Exploratory Data Analysis):** Analyzed trends using Matplotlib and Seaborn.  
4. **Visualization & Dashboard:** Built an interactive dashboard using Streamlit for dynamic exploration.  

---

## 📊 5. Key Findings
- **Year-over-year trend:** Average daily rentals increased from **3,406 in 2011** to **5,600 in 2012**, up about **64%**.
- **Season:** Using the notebook's season labels, average daily rentals were highest in **fall (5,644)** and lowest in **spring (2,604)**.
- **Weather:** Clear or partly cloudy days averaged **4,877 rentals**, about **2.7×** the **1,803** recorded per day in light rain or snow.
- **Working-day status:** Working days averaged **4,585 rentals**, about **6% more** than non-working days (**4,330**).
- **Day of the week:** Friday had the highest daily average (**4,690**), while Sunday had the lowest (**4,229**).

---

## 🚀 6. Results / Output
- Processed **17,000+ records** and ensured 100% data integrity after cleaning.  
- Created **5 visualizations** illustrating seasonal and hourly demand trends.  
- Developed an **interactive Streamlit dashboard** for real-time exploration of usage patterns.
- Exported the processed daily dataset as `Bike_Sharing.csv`. 
- Presented findings applicable for **urban transportation planning** and **bike availability optimization**.

---

## Setup Environment - Shell/Terminal
mkdir Proyek_Analisis_Data<br>
cd Proyek_Analisis_Data<br>
pipenv install<br>
pipenv shell<br>
pip install -r requirements.txt

## Run steamlit app
streamlit run Dashboard-Streamlit.py
