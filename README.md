# 🌦️ API Scaling Assignment

## 📌 Project Overview

This project demonstrates how to fetch real-time weather data from an API and prepare it for machine learning by applying feature scaling techniques.

The data is collected from the Open-Meteo API and processed using Python libraries like Pandas and Scikit-learn.

---

## 🚀 Tasks Completed

### ✅ Task 1 — Fetch and Load API Data

* Called the Open-Meteo API to get hourly weather data
* Extracted:

  * `time`
  * `temperature_2m`
  * `windspeed_10m`
* Loaded the data into a Pandas DataFrame
* Displayed first 5 rows using `.head()`

---

### ✅ Task 2 — Feature Scaling

* Applied:

  * **MinMaxScaler** on `temperature_2m`
  * **StandardScaler** on `windspeed_10m`
* Created new columns:

  * `temp_normalized`
  * `wind_standardized`
* Displayed updated DataFrame

---

## 🧠 Why Feature Scaling?

* **MinMaxScaler** scales values between 0 and 1, making it useful for features like temperature where values lie in a fixed range.
* **StandardScaler** standardizes data with mean 0 and standard deviation 1, which helps handle variations in wind speed effectively.

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* Requests
* Scikit-learn
* Jupyter Notebook / Google Colab

---

## 📂 Project Structure

```
api-scaling-assignment/
│── api_scaling_assignment.ipynb
│── README.md
```

---

## ▶️ How to Run

1. Open the notebook in Jupyter Notebook or Google Colab
2. Run all cells step by step
3. View the processed DataFrame output

---

## 🔗 API Used

Open-Meteo Weather API:
https://api.open-meteo.com/

---

## 📌 Author

**Krutika Gajanan Bhoi**

---

## ⭐ Notes

This project is created as part of a machine learning/data preprocessing assignment.

---
