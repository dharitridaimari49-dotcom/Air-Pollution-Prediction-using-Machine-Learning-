# AIR QUALITY PREDICTION USING MACHINE LEARNING

1.Abstract:

Air pollution is a major environmental issue affecting human health and the ecosystem. The objective of this project is to predict PM2.5 concentration using various air pollutants such as PM10, NO, NO2, NOx, NH3, and SO2. A Machine Learning approach using Linear Regression is applied to analyze the relationship between these pollutants and PM2.5 levels. The model is trained and tested on historical air quality data and evaluated using the R² Score.

2. Introduction

Air quality monitoring is essential for understanding pollution levels and taking preventive measures. PM2.5 is one of the most harmful pollutants because its tiny particles can enter the lungs and bloodstream. This project uses Machine Learning to predict PM2.5 values based on other pollutant measurements.

3. Objectives

* To analyze air quality data.
* To clean and preprocess the dataset.
* To build a Linear Regression model.
* To predict PM2.5 concentration.
* To evaluate model performance using R² Score.

4. Dataset Description

The dataset contains air quality measurements collected at different timestamps.

### Attributes Used

* Timestamp
* PM2.5 (µg/m³) – Target Variable
* PM10 (µg/m³)
* NO (µg/m³)
* NO2 (µg/m³)
* NOx (ppb)
* NH3 (µg/m³)
* SO2 (µg/m³)

## 5. Methodology

### Step 1: Data Collection

The air quality dataset was loaded into the Jupyter Notebook environment using Pandas.

### Step 2: Data Preprocessing

* Loaded dataset using Pandas.
* Removed unnecessary columns such as Timestamp.
* Handled missing values.
* Prepared data for Machine Learning.

### Step 3: Feature Selection

Input Features (X):

* PM10
* NO
* NO2
* NOx
* NH3
* SO2

Target Variable (y):

* PM2.5

### Step 4: Data Splitting

The dataset was divided into:

* Training Data: 80%
* Testing Data: 20%

### Step 5: Model Training

Linear Regression algorithm was used to train the model on the training dataset.

### Step 6: Prediction

The trained model predicted PM2.5 values using the testing dataset.

### Step 7: Evaluation

Model performance was evaluated using R² Score and visualization techniques.

## 6. Tools and Technologies Used

* Python
* VS Code
* Jupyter Notebook
* Pandas
* Matplotlib
* Scikit-learn

## 7. Results

The Linear Regression model successfully predicted PM2.5 values from the given pollutant measurements. A scatter plot was generated to compare actual and predicted values. The model performance was measured using the R² Score.

## 8. Advantages

* Simple and easy to implement.
* Helps monitor air quality.
* Provides quick predictions.
* Supports environmental analysis.

## 9. Limitations

* Accuracy depends on data quality.
* Linear Regression assumes a linear relationship.
* Missing or incorrect data may affect performance.

## 10. Future Scope

* Use Random Forest and XGBoost for better accuracy.
* Build a real-time air quality monitoring system.
* Develop a web application using Streamlit.
* Integrate IoT sensors for live data collection.

## 11. Conclusion

This project demonstrates the use of Machine Learning for air quality prediction. Linear Regression was applied to predict PM2.5 levels using other pollutant measurements. The model was successfully trained, tested, and evaluated. The project shows how Machine Learning can be used to support environmental monitoring and decision-making.

## 12. References

1. Scikit-learn Documentation
2. Pandas Documentation
3. Matplotlib Documentation
4. Air Quality Dataset Used in the Project
