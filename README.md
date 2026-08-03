# SmartAgriculture
## Notebook Summary: Environmental Metrics for Optimized Cassava Farming

This notebook performs an in-depth analysis of environmental sensor data relevant to cassava farming, with the ultimate goal of building predictive models for 'Moisture' levels. The analysis focuses on data loading, preprocessing, handling missing values, feature engineering, and comparing various machine learning models against a persistence baseline, with a special emphasis on the impact of data reconstruction on model performance.

### 1. Data Loading and Initial Preprocessing
- **Multiple CSV Files**: The notebook begins by loading environmental sensor data from numerous CSV files, combining them into a single DataFrame.
- **Timestamp Creation**: Raw 'Time' and 'Date' information from filenames and the CSV content are parsed and combined to create a unified 'Timestamp' column. Regular expressions are used to clean time strings.
- **Column Cleanup**: Irrelevant temporary columns like 'source_file', 'Time_clean', and 'Date' are dropped.

### 2. Missing Data Identification and Analysis
- **Date Range Gaps**: The notebook identifies complete missing date ranges within the dataset, highlighting significant periods where no data was recorded (e.g., a 19-day gap).
- **Missing Timestamps**: A granular analysis identifies individual missing 5-second interval timestamps within the overall data range, indicating gaps in continuous sensor readings.
- **Gap Summarization**: Large gaps in the data are summarized by their start, end, and duration.
