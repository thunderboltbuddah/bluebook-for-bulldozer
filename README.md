# 🚜 Bulldozer Price Prediction - Time Series Regression

This project is a machine learning regression task aimed at predicting the auction sale price of bulldozers. It was completed as a milestone project for a Python programming course, utilizing historical data from the Kaggle "Blue Book for Bulldozers" competition.

---

### 📌 Project Overview
The goal of this project is to predict the sale price of heavy equipment based on its usage, equipment type, and time of sale. This project demonstrates a full data science workflow for **Time Series** data, focusing on feature engineering and ensemble learning.

### 🛠 Technologies Used
* **Python**
* **Pandas** (Data manipulation)
* **NumPy** (Numerical operations)
* **Scikit-Learn** (Random Forest Regressor)
* **Matplotlib** (Data visualization)

---

### 🚀 Key Features

#### 1. Data Preprocessing & Feature Engineering
* **Date Parsing:** Converted raw dates into structured temporal features (Sale Year, Month, Day, Day of Week, etc.).
* **Missing Value Handling:** Implemented strategies to fill numerical and categorical gaps in the dataset.
* **Categorical Encoding:** Converted string data into categories compatible with Scikit-learn.

#### 2. Exploratory Data Analysis (EDA)
* Visualized price distributions and sale trends over time using **Matplotlib**.
* Analyzed the relationship between machine age/model and final auction price.

#### 3. Machine Learning Modeling
* **Algorithm:** Implemented a `Random Forest Regressor`.
* **Evaluation:** Used custom scoring functions to assess performance on training and validation sets, specifically focusing on **RMSLE** (Root Mean Square Log Error).

---

### 📁 Dataset Information
Link : https://www.kaggle.com/competitions/bluebook-for-bulldozers/overview
The project uses the **TrainAndValid.csv** dataset, which includes:
* **Machine details:** Model type, size, and specific equipment configurations.
* **Usage data:** Machine hours and year of manufacture.
* **Temporal data:** Specific auction dates.

*Note: Benchmark files for median predictions and baseline random forest results are included for performance comparison.*

---

### 🏁 Getting Started

1. **Environment Setup:** Ensure you have the required Python libraries installed. You can find environment details in the `env/` folder.
2. **Execution:** Open and run the `main.ipynb` Jupyter Notebook to execute the full analysis and model training pipeline.
3. **Data:** Check the `data/` folder for input datasets and generated prediction outputs.

---
*This milestone showcases the practical application of regression techniques to solve a real-world business pricing problem.*
