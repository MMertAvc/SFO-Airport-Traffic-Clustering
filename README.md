# ✈️ San Francisco Airport Passenger Traffic - Clustering Analysis

## 📋 Project Summary

This project applies Unsupervised Machine Learning techniques to segment air traffic patterns based on passenger statistics from San Francisco International Airport (SFO). By utilizing the **K-Means clustering algorithm**, the project identifies hidden operational patterns across different geographical regions, pricing categories, and time periods.

## 🎯 Key Objectives

- **Data-Driven Segmentation:** To group flight activity into meaningful clusters based on passenger volume, region, and pricing (Low Fare vs. Other).
- **Optimal Cluster Detection:** To implement the **Elbow Method** utilizing the `Yellowbrick` visualizer library to mathematically determine the ideal number of clusters.
- **Temporal Feature Engineering:** To accurately process chronological data by splitting the raw 'Activity Period' (YYYYMM) into discrete 'Year' and 'Month' features, preventing algorithmic bias.

## 🛠️ Technical Approach

- **Data Preprocessing:** Cleaned categorical features and transformed them into machine-readable formats using `get_dummies()`.
- **Feature Scaling:** Crucially applied `StandardScaler` prior to clustering. This ensures that massive numerical features (like Passenger Count) do not disproportionately dominate smaller scale or binary features (like Geographic Region or Price Category).
- **Machine Learning & Visualization:** Trained the KMeans model on the scaled dataset and visualized the resulting segments using `Matplotlib` and `Seaborn`. Evaluated cluster quality using the `silhouette_score`.

## 💼 Business Value

For airport authorities and airlines, understanding distinct clusters of flight activity is vital for resource allocation. This model helps identify operational "personas" (e.g., high-volume domestic flights vs. low-volume international flights), enabling better terminal planning, targeted marketing for low-fare routes, and optimized staffing based on seasonal (month/year) traffic patterns.
