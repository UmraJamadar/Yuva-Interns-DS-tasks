# Last-Mile Logistics Performance Analysis, Predictive Modeling & SLA Optimization
An end-to-end data science and machine learning project focused on optimizing last-mile delivery performance.This project spans initial dataset preprocessing,exploratory data analysis (EDA), 
interactive visualizations, predictive duration forecasting, and dynamic service-level agreement (SLA) routing optimization.

##  Project Overview 
Week 1: Problem Definition & Data Preprocessing
  * Cleaned raw delivery logs, resolved missing values, parsed timestamps, and transformed raw geolocation coordinates into spatial Haversine distance (`Distance_km`).
Week 2: Data Cleaning & Schema Structuring
  * Standardized data formats, removed extreme outliers, and formatted attributes across temporal, environmental, spatial, and courier dimensions.
Week 3: Exploratory Data Analysis (EDA) & Data Visualization
  * Evaluated statistical distributions and visual correlations using `matplotlib` and `seaborn`. Identified traffic congestion and adverse weather as primary operational delay drivers.
Week 4: Predictive Modeling, Hyperparameter Tuning & SLA Optimization
  * Built and benchmarked multi-model machine learning regression pipelines using `scikit-learn`. Optimized a Random Forest Regressor to forecast delivery durations and designed a dynamic ETA buffer function.

##  Dataset Summary
* Dataset File: `cleaned_delivery_data.csv` / `cleaned_delivery_data.xls`
* Total Records: 276 cleaned observations
* Target Variable: `Delivery_Time_min` (Continuous delivery duration in minutes)

### Feature Architecture
* Spatial / Distance : `Distance_km`, `Store_Latitude`, `Store_Longitude`, `Drop_Latitude`, `Drop_Longitude` | Geographical boundaries and route distances 
* Environmental : `Weather`, `Traffic`, `Area` | Weather conditions, traffic congestion levels, and region type 
* Courier / Fleet : `Vehicle`, `Agent_Age`, `Agent_Rating` | Transport modes and courier profile metrics 
* Temporal / Metadata : `Order_ID`, `Order_Date`, `Order_Hour`, `Category` | Timestamp metadata and product category

## Model Performance & Benchmarks (Week 4 Results)
Five supervised regression models were trained and evaluated on an 80/20 train-test split (`X_train`: 220, `X_test`: 56). Hyperparameter tuning was performed via 
5-fold cross-validation (`GridSearchCV`).

### Regression Model Comparison
| Rank | Model Architecture | Root Mean Squared Error (RMSE) | Mean Absolute Error (MAE) | R-Squared
| 1 | Random Forest Regressor (Tuned) | 5.65 min | 4.42 min | 0.8992 
| 2 | Gradient Boosting Regressor | 5.84 min | 4.41 min | 0.8924
| 3 | Linear Regression | =5.95 min | 4.60 min | 0.8882
| 4 | Ridge Regression | 5.97 min | 4.57 min | 0.8873
| 5 | Decision Tree Regressor | 8.20 min | 6.41 min | 0.7876

### Key Feature Importances
1. `Distance_km` (94.45%): Predominant determinant of fulfillment duration.
2. Spatial Boundaries (`Drop_Latitude`, `Store_Longitude`) (~3.15%): Micro-routing and localized drop-off geometry.
3. Courier Demographics (`Agent_Age`, `Agent_Rating`) (~1.24%): Minor direct impact compared to travel distance.
4. Environmental Conditions (`Weather`, `Traffic`) (~1.16%): Multiplicative delay drivers during peak fulfillment hours.

## Operational Recommendations & Optimization
1. Dynamic ETA Calculation & Buffering: Incorporate real-time traffic condition weighting. Automatically apply a 20% buffer during `Traffic Jam` conditions and a 15% safety buffer during adverse weather (`Stormy`/`Rainy`).
2. Fleet Allocation Strategy: Assign light EV bikes and scooters for short urban routes under 5 km, reserving motorbikes and vans for trips exceeding 5 km.
3. Spatial Micro-Hub Deployment: Placing micro-fulfillment centers in dense delivery zones reduces average route distance (`Distance_km`), yielding an estimated 35% reduction in total fulfillment duration.
