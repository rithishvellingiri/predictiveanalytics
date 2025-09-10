Room Occupancy Prediction Project :

This project applies Machine Learning, Clustering, Time Series Forecasting, and Statistical Tests to predict and analyze room occupancy based on sensor data.

✨ Features :

Classification (Random Forest Classifier)

Predicts whether a room is occupied or not.

Provides confusion matrix, precision-recall curve, and feature importance.

Clustering (KMeans & Agglomerative)

Groups occupancy patterns using clustering techniques.

Includes Elbow method, scatter plots, dendrograms.

Time Series Forecasting (ARIMA)

Forecasts hourly occupancy count.

Evaluates performance with Mean Squared Error (MSE).

Statistical Analysis (Sign Test)

Compares temperature differences between occupied vs non-occupied rooms.

Provides p-value significance testing and boxplots.

📂 Project Structure :
├── occupancy1.xlsx       #dataset
├── main.py               #main code 
├── README.md             

Install Dependencies and run the project 

📊 Methods & Visualizations :

Classification :

Confusion Matrix (Heatmap)

Feature Importance (Bar Plot)

Precision-Recall Curve

Clustering :

Elbow Method (WCSS Curve)

KMeans Scatter Plot

Dendrogram (Hierarchical Clustering)

Agglomerative Clustering Scatter Plot

Time Series Forecasting :

ARIMA Model Summary

Actual vs Forecast Plot

Forecast Residuals Plot

Statistical Sign Test :

Positive & Negative differences in temperature

p-value for significance testing

Boxplot of Temperature vs Occupancy

License :

This project is licensed under the MIT License.
