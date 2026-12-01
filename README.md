# ✈️ Flight Fare Prediction Using Machine Learning

## 📌 Project Overview

Flight ticket prices fluctuate depending on several factors, including airlines, journey dates, routes, flight duration, and number of stops. This project aims to develop a machine learning model that predicts flight fares based on historical flight data, helping travelers estimate ticket costs and plan their journeys.

This is an individual end-to-end machine learning project covering data analysis, preprocessing, feature engineering, model training, hyperparameter tuning, evaluation, and fare prediction.

## 🎯 Project Objectives

- Perform comprehensive Exploratory Data Analysis (EDA).
- Identify the major factors influencing flight ticket prices.
- Clean and preprocess the dataset for machine learning.
- Train and compare multiple regression algorithms.
- Optimize model performance using hyperparameter tuning.
- Develop a reusable flight fare prediction function.
- Recommend the best-performing model for production.

## 📊 Dataset Description

The dataset contains **10,683 records and 11 columns** representing historical flight information from 2019.

| Feature | Description |
|---|---|
| Airline | Name of the airline |
| Date_of_Journey | Date of the flight journey |
| Source | Departure city |
| Destination | Arrival city |
| Route | Route followed by the flight |
| Dep_Time | Flight departure time |
| Arrival_Time | Flight arrival time |
| Duration | Total flight duration |
| Total_Stops | Number of intermediate stops |
| Additional_Info | Additional flight information |
| Price | Flight ticket price in INR (target variable) |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- Joblib
- Jupyter Notebook
- Google Colab

## ⚙️ Project Workflow

### 1. Data Understanding and Cleaning

- Examined dataset structure and statistical summaries.
- Handled missing values and duplicate records.
- Standardized inconsistent categorical values.
- Identified invalid flight durations.
- Converted date, time, duration, and stop-count features.

### 2. Feature Engineering

- Extracted journey-date information.
- Extracted departure and arrival hours and minutes.
- Converted flight duration into minutes.
- Converted total stops into numerical values.
- Applied categorical encoding and preprocessing pipelines.

### 3. Exploratory Data Analysis (EDA)

Performed detailed analysis of:

- Flight price distribution.
- Airline-wise fare variation.
- Source and destination-wise prices.
- Flight duration versus ticket price.
- Number of stops versus ticket price.
- Journey dates and seasonal pricing patterns.
- Departure times and additional flight information.
- Feature correlations and price outliers.

### 4. Data Preprocessing and Validation

- Applied One-Hot Encoding for categorical variables.
- Implemented preprocessing pipelines.
- Used chronological train-test splitting to evaluate performance on later journey dates.
- Applied time-aware cross-validation for model selection.
- Used random cross-validation as supplementary analysis.

### 5. Machine Learning Models

The following regression algorithms were implemented and compared:

| S.No. | Model |
|---:|---|
| 1 | Dummy Regressor |
| 2 | Ridge Regression |
| 3 | Decision Tree Regressor |
| 4 | Random Forest Regressor |
| 5 | Extra Trees Regressor |
| 6 | HistGradientBoosting Regressor |
| 7 | XGBoost Regressor |
| 8 | LightGBM Regressor |
| 9 | CatBoost Regressor |

### 6. Hyperparameter Tuning

RandomizedSearchCV was applied to the following algorithms to optimize their performance:

- Extra Trees
- XGBoost
- LightGBM
- CatBoost

Mean Absolute Error (MAE) was used as the primary model-selection metric.

## 🏆 Best Performing Model

**Tuned LightGBM (Light Gradient Boosting Machine)** was selected as the best-performing model based on time-aware cross-validation MAE.

### Final Model Performance

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.9376 |
| Mean Absolute Error (MAE) | ₹583 |
| Root Mean Squared Error (RMSE) | ₹934 |
| Mean Absolute Percentage Error (MAPE) | 7.48% |
| Time-aware CV MAE | Approximately ₹909 |
| Predictions within ₹500 | 62.0% |
| Predictions within ₹1,000 | 83.7% |
| Saved Model Size | Approximately 1.5 MB |

The model explains approximately **93.76% of the variation in flight fares** on the chronological holdout test dataset, with an average absolute prediction error of approximately ₹583.

## 📈 Key Findings

- Airline selection significantly influences flight ticket prices.
- Connecting flights generally have higher fares than non-stop flights in the analyzed dataset.
- Flight duration and number of stops are important pricing factors.
- Journey dates and flight routes influence fare variation.
- Premium and business-class tickets contribute to the right-skewed price distribution.
- Tuned LightGBM achieved the lowest time-aware cross-validation MAE among the evaluated models.

## 🧠 Model Deployment and Prediction

The selected LightGBM model was retrained on the complete cleaned dataset and saved using Joblib.

A standalone prediction module was developed to estimate flight fares based on user-provided flight information.

The notebook generates the following model artifacts:

- `best_flight_fare_model.pkl` — Trained model artifact.
- `flight_fare_predictor.py` — Standalone flight fare prediction module.

## 🚧 Challenges Faced

| Challenge | Technique Used |
|---|---|
| Missing values | Missing-record handling |
| Duplicate records | Duplicate removal |
| Inconsistent categorical values | Text standardization |
| Complex date and time formats | Feature engineering |
| Categorical variables | One-Hot Encoding |
| Invalid flight durations | Data validation |
| Extreme ticket prices | Outlier analysis |
| Model overfitting | Cross-validation and model complexity control |
| Model optimization | RandomizedSearchCV |
| Future-date evaluation | Chronological train-test splitting |

## 🚀 How to Run the Project

### Step 1: Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm catboost openpyxl joblib notebook
```

### Step 2: Download the dataset

Download and extract the flight fare dataset.

[Download Flight Fare Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/flight-fare.zip)

### Step 3: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 4: Execute the project

- Open the Flight Fare Prediction notebook.
- Provide the `Flight_Fare.xlsx` dataset.
- Run all notebook cells sequentially.
- Review the visualizations, model comparison, and evaluation results.
- Use the generated prediction function to estimate flight fares.

Alternatively, the notebook can be executed using Google Colab.

## ⚠️ Project Limitations

- The dataset contains historical flight information from 2019.
- Booking lead time, passenger demand, fuel prices, and real-time market conditions are unavailable.
- Premium and business-class fares have limited representation.
- The chronological holdout dataset does not contain fares above ₹20,000.
- Performance on unseen flight schedules and present-day prices requires further validation.

## 🔮 Future Enhancements

- Integrate real-time flight pricing data.
- Include booking lead time and seasonal demand.
- Improve prediction performance for premium flights.
- Develop an interactive web application using Streamlit or Flask.
- Deploy the prediction model through a REST API.
- Retrain the model periodically using updated flight data.

## 📝 Conclusion

This project successfully demonstrates an end-to-end machine learning approach to flight fare prediction. Through comprehensive data analysis, feature engineering, model comparison, and hyperparameter tuning, Tuned LightGBM was identified as the best-performing model, achieving an R² score of 0.9376 and an MAE of ₹583 on the historical holdout dataset.

The developed model provides a useful foundation for flight fare estimation and data-driven travel planning. Further validation using recent flight data would improve its suitability for real-world applications.

## 👨‍💻 Author

Individual Machine Learning Capstone Project

**Project ID:** PRCP-1025 – Flight Price Prediction

## ⭐ Acknowledgements

This project was developed as part of a machine learning capstone project to demonstrate practical skills in data analysis, regression modeling, model optimization, and predictive analytics.

If you find this project useful, consider giving the repository a star! ⭐
