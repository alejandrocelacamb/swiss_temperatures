# 🇨🇭 Swiss Temperature Analysis (1864–2020)

A small **practice notebook** using **raw historical climate data** from [MeteoSwiss](https://www.meteoswiss.admin.ch/home/climate/swiss-climate-in-detail/Swiss-temperature-mean.html).  
The goal is to practice **time series analysis** with real data using Python and Pandas, and to explore long-term temperature trends in Switzerland.

---

## 📊 Project Overview

- **Data source:** MeteoSwiss – Monthly average temperatures (1864–2020)  
- **Tech stack:** `Python`, `Pandas`, `Matplotlib`  
- **Main objectives:**
  - Load and clean a raw `.txt` dataset with metadata
  - Reshape data using `stack()` and `period_range()`
  - Compute annual and decadal averages with `resample()` and `rolling()`
  - Visualize long-term temperature trends
  - Visualize cycles and seasonality 

---

## 🌡️ Key Insights

- Clear upward trend in mean temperature since the **1970s**  
- Acceleration of warming in the **last 30 years**  
- Rolling 10-year average smooths volatility and highlights the long-term shift

---

## 🧰 Files

| File | Description |
|------|--------------|
| `swiss_temperature.ipynb` | Main notebook with data cleaning, transformation and visualization |
| `c2_10.18751-Climate-Timeseries-CHTM-1.1-swiss.txt` | Raw temperature dataset from MeteoSwiss |

---

## 📈 Preview

![Temperature Evolution in Switzerland](images/rolling_temperature.png)

---

## 👨‍💻 Author
**Alejandro Cela Camba**  
*Data Analyst — Practicing time series with real data*  
[LinkedIn](https://www.linkedin.com/in/alejandrocelacamb) | [GitHub](https://github.com/alejandrocelacamb)

---

