# 📊 Insurance Dataset – Exploratory Data Analysis (EDA)

## 📌 Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on an **Insurance dataset** to uncover insights, clean data, and prepare it for machine learning models.
The dataset contains customer demographic and medical details such as **age, BMI, smoking habits, region, and insurance charges**.

## 🎯 Objectives

* Clean and preprocess the dataset for analysis.
* Explore and visualize relationships between variables.
* Perform statistical tests to validate relationships.
* Prepare the final dataset for model training.

## 🛠 Steps Performed

### 1️⃣ Data Cleaning

* Handled **missing values** (if any).
* Removed duplicates.
* Corrected inconsistent column formats.

### 2️⃣ Feature Engineering

* Converted categorical variables to **numeric** using one-hot encoding.
* Created **binary features** such as `is_female`, `is_smoker`.
* Generated **BMI category** feature (`Healthy weight`, `Overweight`, `Obesity`).

### 3️⃣ Feature Scaling

* Applied **StandardScaler** on numeric features (`age`, `bmi`, `children`) for normalization.

### 4️⃣ Statistical Analysis

* **Pearson Correlation** to check linear relationship between numerical features and `charges`.
* **Chi-Square Test** to check dependence between categorical features and `charges` (using significance level α = 0.05).

### 5️⃣ Data Visualization

* Histograms, boxplots, and pairplots for distribution analysis.
* Heatmaps for correlation visualization.

### 6️⃣ Final Dataset

* Produced a clean and fully processed dataset ready for **machine learning model training**.

## 📂 Project Structure

```
📁 insurance-eda
│── 📄 insurance.csv           # Raw dataset
│── 📄 insurance_eda.ipynb     # Jupyter Notebook with analysis
│── 📄 requirements.txt        # Python dependencies
│── 📄 README.md               # Project documentation
```

## 📊 Insights

* **Smoking** has the strongest impact on insurance charges.
* Higher **BMI** is positively correlated with higher charges.
* Certain regions have noticeable differences in average charges.

## 🧰 Technologies Used

* **Python**
* **Pandas, NumPy** – Data handling
* **Matplotlib, Seaborn** – Visualization
* **Scikit-learn** – Scaling & preprocessing
* **SciPy** – Statistical tests

## 🚀 Next Steps

* Apply regression models to predict `charges`.
* Evaluate model performance using metrics like RMSE & R².

---


