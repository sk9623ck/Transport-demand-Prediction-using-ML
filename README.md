# 🚍 Transport Demand Prediction using Machine Learning

## 📌 Project Overview

This project focuses on **predicting transport demand (number of seats sold per ride)** for bus and shuttle services operating towards Nairobi. The objective is to help transport operators optimize **capacity planning, scheduling, and operational efficiency** using data-driven insights.

The dataset consists of multiple routes originating from towns northwest of Nairobi, with demand influenced by **temporal patterns, traffic conditions, and travel behaviour trends**. 

---

## 🎯 Business Problem

Transport companies often struggle with:

* Underutilized vehicle capacity
* Overcrowded peak-hour trips
* Inefficient scheduling and pricing strategies

By building a regression-based prediction model, this project aims to:

* Forecast seat demand for each trip
* Improve fleet allocation and route planning
* Enable dynamic pricing and better operational decisions

---

## 📊 Dataset Description

The dataset contains operational ride details such as:

* `ride_id` – Unique trip identifier
* `travel_date`, `travel_time` – Departure schedule
* `travel_from`, `travel_to` – Route origin and destination
* `car_type` – Bus or shuttle
* `max_capacity` – Total available seats
* `payment_method` – Ticket purchase method

The **target variable** is:
👉 `seats_sold` — calculated by aggregating seat bookings per ride. 

---

## ⚙️ Project Workflow

### 1️⃣ Data Preprocessing

* Loaded and merged ride-level booking data
* Removed duplicate ride records
* Created target feature (`seats_sold`)
* Handled datetime formatting and missing values

### 2️⃣ Feature Engineering

* Combined date and time into `travel_datetime`
* Extracted temporal features:

  * Day of week
  * Month
  * Hour
  * Weekend indicator
* Created **Load Factor**
  [
  \text{Load Factor} = \frac{\text{Seats Sold}}{\text{Max Capacity}}
  ]

### 3️⃣ Exploratory Data Analysis

Key insights discovered:

* Average seats sold per ride ≈ **8.26**
* Peak demand observed during **early morning hours (5–8 AM)**
* Average load factor ≈ **39%**, indicating unused capacity
* Demand shows **right-skewed distribution** (many low-occupancy trips)

These trends highlight strong **temporal demand patterns**. 

### 4️⃣ Modeling Approach

Models considered:

* Random Forest Regressor
* Gradient Boosting Regressor

Pipeline components used:

* Train-test split
* Feature encoding (OneHotEncoder)
* Feature scaling (StandardScaler)
* Hyperparameter tuning (GridSearchCV)

Evaluation metrics:

* Mean Squared Error (MSE)
* R² Score

---

## 📈 Key Findings

* Weekend trips account for ~25% of total demand
* Some rides exceed 100% load factor → possible overbooking or data anomalies
* Demand patterns strongly correlate with **time-based features**
* Significant scope exists for **schedule optimization and demand balancing**

---

## 💡 Business Applications

✔ Capacity planning and fleet optimization
✔ Dynamic pricing during high-demand periods
✔ Efficient driver and maintenance scheduling
✔ Improved passenger experience through reduced overcrowding

---

## 🛠️ Tech Stack

* **Python**
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## 🚀 Future Improvements

* Integrate **weather and holiday datasets**
* Apply **time-series forecasting models** (XGBoost, LightGBM, Prophet)
* Perform **route-level demand clustering**
* Deploy model using **Flask / FastAPI / Streamlit**

---

## 🤝 Contribution

Suggestions and improvements are welcome. Feel free to fork the repository and submit pull requests.

---
