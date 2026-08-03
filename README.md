# SmartAgriculture
## Summary: An IoT Edge Computing and Machine Learning Framework for Multi-horizon Soil Moisture Forecasting Using Leakage-free Reconstructed Sensor Data in Smart Cassava Farming

This notebook implements a leakage-free machine learning framework for multi-horizon soil moisture forecasting using IoT sensor data collected from a smart cassava farm. The workflow includes data preprocessing, missing-data treatment, leakage-free reconstruction of a prolonged sensor outage, feature engineering, model development, benchmark comparison (Persistence and ARIMA), sensitivity analysis using reconstructed and non-reconstructed datasets, and comprehensive model evaluation across multiple forecasting horizons.

### 1. Data Loading and Initial Preprocessing
- **Multiple CSV Files**: The notebook begins by loading environmental sensor data from numerous CSV files, combining them into a single DataFrame.
- **Timestamp Creation**: Raw 'Time' and 'Date' information from filenames and the CSV content are parsed and combined to create a unified 'Timestamp' column. Regular expressions are used to clean time strings.
- **Column Cleanup**: Irrelevant temporary columns like 'source_file', 'Time_clean', and 'Date' are dropped.

### 2. Missing Data Identification and Analysis
- **Date Range Gaps**: The notebook identified complete missing date range within the dataset, highlighting significant periods where no data was recorded (Feb 19 to March 8).
- **Missing Timestamps**: A granular analysis identifies individual missing 5-second interval timestamps within the overall data range, indicating gaps in continuous sensor readings.
- **Gap Summarization**: Large gaps in the data are summarized by their start, end, and duration.

  ### 3. Leakage Free Data Reconstruction and Imputation
- **Full Time Series Creation**: A complete time series index at a 5-second frequency is generated, covering the entire observed period.
- **Profile-Based Imputation**: To provide realistic imputations, a 'causal profile' was created. This involved extracting and averaging sensor values for each 5-second time slot from the data *preceding* the largest outage. This profile captures the typical daily patterns of temperature, humidity, and moisture. The identified outage period was then reconstructed using this causal profile. Each missing 5-second interval within this period was filled with the corresponding average value from the causal time-of-day profile. Flags were added to indicate which values were originally missing and which were subsequently reconstructed.

### 4. Descriptive Statistics and Outlier Detection
- **Initial Statistics**: Descriptive statistics are calculated for the key sensor features to understand their central tendency, spread, and range.
- **Outlier Identification**: Outliers are identified based on predefined thresholds (e.g., 'C02' > 800, 'Temperature' > 70).
- **Outlier Removal**: Extreme temperature outliers (temperatures > 70) are removed from the `df_complete` dataset to prevent skewing analysis.
- **Post-Outlier Statistics**: Descriptive statistics are re-calculated after outlier removal to show the effect of this cleaning step.
-
-     ### 5. Dataset Preparation for Modeling
- **Original vs. Reconstructed Datasets**: Two main datasets are prepared for comparative modeling:
    - `df_reconstructed`: The `df_complete` dataset, which includes the imputed and cleaned data.
    - `df_non_reconstructed`: The original `df` DataFrame before extensive imputation, used to represent data without reconstruction.
- **Per-Minute Resolution**: Both datasets are resampled to a per-minute resolution, averaging sensor readings within each minute. This step is crucial for managing the high-frequency 5-second data and preparing it for feature engineering.
- **Partial Interpolation for Non-Reconstructed**: For the `df_non_reconstructed` data, a portion of its missing values are interpolated to make it suitable for feature engineering and modeling while still representing a less complete dataset.

  ### 6. Leakage-Free Feature Engineering
- **Time-Based Features**: Features such as 'hour', 'day_of_week', and 'day_of_year' are extracted. Cyclical encodings (sin/cos transformations) are applied to 'hour' and 'day_of_week' to capture periodicity.
- **Lag Features**: Lags for 'Moisture', 'Temperature', and 'Humidity' are created for various past intervals (e.g., 1, 5, 15, 30, 60 minutes) to capture temporal dependencies.
- **Rolling Statistics**: Rolling means and standard deviations for 'Moisture', 'Temperature', and 'Humidity' are calculated over different window sizes (e.g., 3, 6, 12, 24 minutes) to incorporate trend and variability.

### 7. Model Definition
- **Supervised ML Models**: The notebook defines several machine learning models for predicting 'Moisture' levels:
    - **Linear Regression**: A simple linear model.
    - **Random Forest Regressor**: An ensemble tree-based model.
    - **XGBoost Regressor**: A gradient boosting framework.
    - **MLP Regressor**: A multi-layer perceptron (neural network).
- **Time Series Model**: An ARIMA (AutoRegressive Integrated Moving Average) model is used for time series forecasting.
- **Persistence Model**: A baseline model where the prediction for the future is simply the last observed value.

### 8. Model Training and Evaluation
- **Forecast Horizons**: Models are trained and evaluated for multiple forecast horizons (1, 2, 5, and 7 days).
- **Leakage-Free Splitting**: Data is split into training and testing sets to ensure no future information leaks into the training process.
- **Metrics**: Each model's performance is assessed using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R2).
- **Comparative Analysis**: Metrics are collected and consolidated for all models, horizons, and both the 'Reconstructed' and 'Non-Reconstructed' datasets.

### 9. Results Analysis
- **Performance Comparison**: A bar plot visualizes the MAE across different models, forecast horizons, and datasets, allowing for easy comparison of performance.
- **Observed vs. Predicted Plots**: Scatter plots are generated to visually compare observed versus predicted 'Moisture' values for the Random Forest model on reconstructed data across different horizons, including a 'perfect prediction' line (y=x).
- **Sensitivity Analysis**: A detailed pivot table is created to quantify the improvement (or degradation) in MAE, RMSE, and R2 when using the 'Reconstructed' dataset compared to the 'Non-Reconstructed' dataset, providing insights into the value of data imputation.
