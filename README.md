#  Customer Churn Prediction

##  Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave a telecom company based on customer demographics, account information, service usage, and billing details.

The project includes data cleaning, exploratory data analysis (EDA), feature preprocessing, visualization, model building, and performance evaluation using multiple machine learning algorithms.

---

##  Project Objectives

* Analyze customer behavior and churn patterns.
* Identify factors affecting customer retention.
* Build predictive machine learning models for churn prediction.
* Compare model performance using different algorithms.
* Generate business insights to reduce customer churn.

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

---

##  Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains information such as:

* Customer ID
* Gender
* Senior Citizen Status
* Partner & Dependents
* Tenure
* Phone Service
* Internet Service
* Contract Type
* Payment Method
* Monthly Charges
* Total Charges
* Churn Status

---

##  Exploratory Data Analysis (EDA)

The following analyses were performed:

### Data Cleaning

* Handling missing values
* Converting data types
* Removing inconsistencies

### Data Exploration

* Dataset structure and summary statistics
* Duplicate value checking
* Churn distribution analysis

### Visualizations

* Customer Churn Distribution
* Gender Distribution
* Contract Type Distribution
* Internet Service Analysis
* Payment Method Analysis
* Contract Type vs Churn
* Gender vs Churn
* Partner vs Churn
* Dependents vs Churn
* Internet Service vs Churn
* Payment Method vs Churn
* Tenure vs Churn
* Monthly Charges vs Churn
* Correlation Heatmap

---

##  Machine Learning Models Used

### 1. Logistic Regression

* Data Standardization using StandardScaler
* Model Training and Prediction
* Performance Evaluation

### 2. Decision Tree Classifier

* Classification Model
* Confusion Matrix Analysis

### 3. Random Forest Classifier

* Ensemble Learning Model
* Performance Comparison

---

##  Model Evaluation

Evaluation Metrics Used:

* Accuracy Score
* Confusion Matrix
* Precision
* Recall
* F1-Score
* Classification Report

### Results

| Model               | Purpose                 |
| ------------------- | ----------------------- |
| Logistic Regression | Churn Prediction        |
| Decision Tree       | Classification          |
| Random Forest       | Ensemble Classification |

Logistic Regression achieved approximately **79% accuracy** and provided a good balance between precision and recall for churn prediction.

---

##  Model Saving

The trained model and scaler are saved using Joblib:

```python
joblib.dump(model, "customer_churn_model.pkl")
joblib.dump(scaler, "scaler.pkl")
```

---


##  Key Insights

* Customers with month-to-month contracts show higher churn rates.
* Customers with shorter tenure are more likely to churn.
* Monthly charges influence churn behavior.
* Contract type plays a significant role in customer retention.

---

##  Author

**Netra Masurkar**

---

##  Future Enhancements

* Hyperparameter Tuning
* XGBoost Implementation
* LightGBM & CatBoost Models
* Feature Engineering
* Deployment using Streamlit
* Real-Time Customer Churn Prediction Dashboard
