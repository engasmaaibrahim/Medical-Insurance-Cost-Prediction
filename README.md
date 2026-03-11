# Medical-Insurance-Cost-Prediction

## Project Description

This project focuses on predicting medical insurance costs using machine learning techniques. 
The model analyzes different personal and health-related factors such as age, BMI, smoking habits, and number of children to estimate the insurance charges.
The goal of this project is to demonstrate how machine learning can help in analyzing healthcare cost patterns and making accurate predictions.

---

## Dataset

The dataset contains information about individuals and their medical insurance charges.

* **Age** – Age of the individual
* **Sex** – Gender of the individual
* **BMI** – Body Mass Index
* **Children** – Number of children/dependents
* **Smoker** – Smoking status
* **Region** – Residential area
* **Charges** – Medical insurance cost (Target Variable)

---

## Project Workflow

### 1. Exploratory Data Analysis (EDA)
* Loaded the dataset using Pandas
* Checked for missing values
* Analyzed data types and dataset structure

### 2. Data visualization

Data visualization was used to understand patterns in the dataset using:

* Matplotlib
* Seaborn

Examples of analysis:

* Distribution of insurance charges
* Relationship between BMI and insurance cost
* Effect of smoking on medical charges

---

### 3. Data Preprocessing

* Converted categorical variables
* Split dataset into **training and testing sets**
* Applied **feature scaling** to improve model performance

---

## Machine Learning Models

### Linear Regression

Used as a baseline model to predict medical insurance charges.

### K-Nearest Neighbors (KNN)

Applied to improve prediction performance by analyzing similarity between data points.

---


## Model Evaluation

The models were evaluated using the **R² Score**, which measures how well the model explains the variance in the target variable.

### Results

- **K-Nearest Neighbors (KNN):** 0.777
- **Linear Regression:** 0.718

The KNN model achieved a higher R² score compared to Linear Regression, indicating better performance in predicting medical insurance costs.


---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Results

The models were compared based on prediction accuracy and evaluation metrics.
Testing multiple algorithms helps identify the most effective model for predicting insurance costs.

---

## Future Improvements

* Try additional machine learning models such as:

  * Random Forest
  * Gradient Boosting
  * XGBoost
* Perform hyperparameter tuning
* Deploy the model as a web application

---

## Author

**Asmaa Ibrahim Moussa**
AI / Machine Learning Engineer
Faculty of Engineering – Helwan University
