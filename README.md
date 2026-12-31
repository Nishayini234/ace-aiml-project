# Wine Quality Estimation 🍷

## Project Overview

Wine Quality Estimation is a Machine Learning project that predicts the quality of wine based on its physicochemical properties.

The project uses the UCI Wine Quality Dataset, which contains information about red and white Vinho Verde wines. A regression-based machine learning approach is used to estimate wine quality scores.

## Objectives

- Explore and understand the Wine Quality Dataset.
- Identify missing values, duplicate records and outliers.
- Perform data cleaning and preprocessing.
- Visualize relationships between wine properties and quality.
- Build and train multiple regression models.
- Compare model performance and identify the best-performing model.
- Perform hyperparameter tuning to improve model performance.

## Dataset

**Dataset Name:** Wine Quality Dataset  
**Source:** UCI Machine Learning Repository  
**Dataset ID:** 186  
**Dataset Link:** https://archive.ics.uci.edu/dataset/186/wine+quality

**Number of Records:** 6,497  
- Red Wine: 1,599 records
- White Wine: 4,898 records

**Number of Input Features:** 11  
**Target Variable:** Quality

The dataset contains 11 physicochemical measurements that are used to predict the sensory quality score of wine.

### Input Features

1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol

**Target Variable:** Quality (sensory score ranging from 0 to 10).

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

1. **Data Collection:** Load the Wine Quality Dataset.
2. **Exploratory Data Analysis:** Examine the dataset using statistical summaries and visualizations.
3. **Data Cleaning:** Handle missing values and duplicate records and examine outliers.
4. **Data Visualization:** Use histograms, boxplots, heatmaps, scatterplots and other graphs to understand the data.
5. **Feature Extraction:** Separate the input features from the target variable.
6. **Train-Test Split:** Divide the dataset into training and testing sets.
7. **Model Training:** Train and compare five regression algorithms.
8. **Model Evaluation:** Evaluate the models using appropriate regression metrics.
9. **Hyperparameter Tuning:** Optimize model parameters to improve performance.
10. **Prediction:** Use the selected model to estimate wine quality scores.

## Machine Learning Algorithms

The following five regression algorithms are implemented:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor

## Model Evaluation

The models are evaluated using the following metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help compare the prediction accuracy and performance of the trained models.

## Model and Preprocessing Storage

The project uses `StandardScaler` for feature standardization in the Linear Regression, Ridge Regression and Lasso Regression pipelines.

**Note:** Separate `.pkl` files for the trained model and preprocessing object have not been included in this repository. The scaler is already integrated into the respective machine learning pipelines within the project itself. Therefore, preprocessing is automatically performed as part of the model pipeline during training and prediction.

## Project Explanation Video

Watch the project explanation video here:

[Click here to watch the video](https://drive.google.com/file/d/1zFIeSeGkgsocxRhyy_wI7SSxDyoBHySP/view?usp=drive_link)

## Expected Outcome

The project aims to develop a regression model that estimates wine quality based on its physicochemical properties.

The predicted quality scores can also be grouped into simplified categories for easier interpretation:

- Low Quality
- Average Quality
- Good Quality

These categories are used only for presenting the prediction results.

## Future Improvements

- Explore additional machine learning algorithms.
- Improve prediction performance through further hyperparameter optimization.
- Develop a simple user interface for entering wine properties and obtaining predicted quality scores.
- Explore feature importance to understand the influence of individual wine properties.

## Conclusion

This project demonstrates how machine learning regression algorithms can be applied to estimate wine quality using physicochemical measurements. It also provides practical experience in data preprocessing, exploratory data analysis, visualization, model training, evaluation and hyperparameter tuning.

---

**Project:** Wine Quality Estimation  
**Domain:** Artificial Intelligence and Machine Learning
