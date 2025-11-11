# Air Quality Analysis and Prediction using CPCB Data (India)

## Overview
This project analyzes and models air quality data collected by the **Central Pollution Control Board (CPCB)**, India’s national environmental authority.  
The dataset includes pollutant concentrations such as PM2.5, PM10, NO2, SO2, CO, O3, and NH3 recorded at various monitoring stations across Indian cities.

By applying data analysis and machine learning techniques, this project aims to:
- Understand air pollution patterns across cities and states.  
- Identify the most critical pollutants and their variations.  
- Predict pollution levels or air quality categories using machine learning models.  

The study demonstrates how open government data can be used for data-driven environmental monitoring and public health awareness.

---

## Objectives
- Perform exploratory data analysis (EDA) on CPCB air quality data.  
- Visualize spatial and pollutant-based patterns across Indian cities.  
- Develop predictive models to estimate pollutant concentrations or AQI categories.  
- Derive insights into major pollution trends and regional variations.  

---

## Data Description
| Column | Description |
|---------|--------------|
| `country`, `state`, `city`, `station` | Location details |
| `last_update` | Timestamp of the observation |
| `latitude`, `longitude` | Station coordinates |
| `pollutant_id` | Pollutant type (e.g., PM2.5, PM10, NO2, etc.) |
| `pollutant_min`, `pollutant_max`, `pollutant_avg` | Pollutant concentration in µg/m³ |

**Data Source:**  
[Central Pollution Control Board (CPCB)](https://cpcb.nic.in/)  
[Open Government Data Platform India](https://data.gov.in/catalog/real-time-air-quality-index)

---

## Exploratory Data Analysis
The analysis includes:
- Distribution of pollutant concentrations by type and city.  
- City-wise and state-wise comparison of pollution levels.  
- Heatmaps showing correlation between pollutants.  
- Geographic mapping of air quality using latitude and longitude.  
- Boxplots and bar charts to highlight pollution variability across regions.  

---

## Machine Learning Approach

### Goal
Predict or classify pollution severity (AQI category) using pollutant readings and location-based features.

### Workflow
1. **Data Preprocessing**  
   - Handle missing values, clean column names, encode categorical variables, and normalize numerical features.

2. **Feature Engineering**  
   - Derive temporal and spatial features from timestamp and location information.

3. **Model Selection**  
   - **Regression Models:** Linear Regression, RandomForestRegressor, XGBoost  
   - **Classification Models:** DecisionTreeClassifier, RandomForestClassifier, LightGBM  

4. **Model Evaluation**  
   - Regression metrics: RMSE, MAE, R²  
   - Classification metrics: Accuracy, Precision, Recall, F1-score  

5. **Cross-Validation**  
   - 5-Fold cross-validation to ensure generalization and model reliability.

---

## Visualizations
- Pollutant concentration trends by city and pollutant type.  
- Heatmap of pollutant correlations.  
- Bar and box plots comparing air quality across states.  
- Interactive geographic map of pollutant concentrations.  

---

## Tech Stack
| Component | Tools Used |
|------------|-------------|
| Data Handling | pandas, numpy |
| Visualization | matplotlib, seaborn, plotly, folium |
| Machine Learning | scikit-learn, xgboost, lightgbm |
| Notebook Environment | Jupyter Notebook |
| Data Source | CPCB, data.gov.in |

---

## Results and Implications
- Identified major pollution hotspots and pollutant trends across Indian cities.  
- PM2.5, PM10, and NO2 emerged as dominant pollutants in urban centers.  
- Predictive models provided reliable estimates of air quality categories.  
- Insights from this study can help policymakers prioritize interventions and raise public awareness about pollution levels.

---

## Future Work
- Integrate weather and meteorological data (temperature, humidity, wind speed) to improve prediction accuracy.  
- Build time series forecasting models (Prophet, LSTM) for long-term AQI prediction.  
- Develop an interactive dashboard for real-time visualization of air quality trends.  

---

## Author
**Parvej**  
Machine Learning and Data Science Enthusiast  
Focus: Data-driven Environmental Insights using Indian Open Data  
GitHub: [https://github.com/parvej8461](https://github.com/parvej8461)

---

## Repository Structure
├── AQI_Project.ipynb # Jupyter notebook with complete analysis
├── data/ # Raw and processed CPCB data
├── README.md # Project documentation


---

## References
- Central Pollution Control Board (CPCB): https://cpcb.nic.in/  
- Open Government Data Platform India: https://data.gov.in/  
- CPCB Air Quality Standards: https://app.cpcbccr.com/  

