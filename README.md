# Texas State Employee Salary Prediction

## 📌 Project Overview
This project focuses on predicting the **annual salary of Texas state employees** using machine learning techniques.  
The goal is to build a **robust, leakage-free, and well-generalized regression model** by applying proper data preprocessing, feature engineering, model comparison, and hyperparameter tuning.

The project demonstrates an **end-to-end machine learning workflow**, following industry best practices.

---

## 🎯 Problem Statement
Given employee-related attributes such as agency information, job classification, employment status, and working hours, the objective is to **predict the ANNUAL salary** of an employee.

This is a **supervised regression problem** where the target variable is continuous.

---

## 📂 Dataset Description
The dataset contains information about **Texas state employees**, including:

- Agency Code and Agency Name  
- Class Title and Class Code  
- Employment status (full-time, part-time, temporary, etc.)  
- Work hours per week (`HRS PER WK`)  
- Hourly rate (`HRLY RATE`)  
- Monthly salary (`MONTHLY`)  

### 🎯 Target Variable
- **ANNUAL** – Annual salary of the employee

---

## 🧹 Data Preprocessing
To ensure model reliability and avoid data leakage, several preprocessing steps were applied.

### 🔹 Columns Dropped
The following columns were removed before modeling:

- `AGENCY`, `CLASS CODE` – Redundant identifiers  
- `GENDER`, `ETHNICITY` – Sensitive attributes (ethical considerations)  
- `EMPLOY DATE`, `employ_year` – Used only for feature derivation  
- `HRLY RATE`, `MONTHLY` – Salary-derived columns (target leakage)  
- `ANNUAL` – Target variable (separated from features)

---

### 🔹 Handling Invalid & Missing Values
- Invalid values in `HRS PER WK` (≤ 0) were treated as missing
- Appropriate cleaning was applied to maintain data consistency

---

## ⚙️ Feature Engineering

### 🔹 Target Encoding
High-cardinality categorical variables were target encoded:

- `AGENCY NAME`
- `CLASS TITLE`

Target encoding was performed **after train–test split** using only training data to prevent leakage.

---

### 🔹 Employment Status Encoding
The `STATUS` column was **one-hot encoded** to represent employment types such as:
- Full-time / Part-time  
- Regular / Temporary  
- Classified / Unclassified / Exempt  

---

### 🔹 Numerical Features
- `HRS PER WK` was retained as a numerical feature due to meaningful variance around the standard 40-hour work week.

---

## 🔀 Train–Test Split
- Data was split into **80% training** and **20% testing**
- All target-based transformations were fitted **only on training data**

---

## 📊 Model Building & Evaluation
Multiple models were trained and evaluated using **R² score** and **RMSE**.

### 🔹 Linear Regression (Baseline)
- Feature scaling applied using `StandardScaler`
- **Test R² ≈ 0.84**
- Served as a strong and interpretable baseline model

---

### 🔹 Random Forest Regressor
- Captured non-linear relationships
- **Test R² ≈ 0.88**
- Showed improvement over linear regression with controlled overfitting

---

### 🔹 Gradient Boosting Regressor
- Best-performing sklearn model
- **Test R² ≈ 0.89**
- Selected for hyperparameter tuning

---

## 🔍 Hyperparameter Tuning
Hyperparameter tuning was performed on the Gradient Boosting model using **RandomizedSearchCV**:

- `n_iter = 30`
- `cv = 3`
- Optimization metric: **R²**

### 🔹 Result
- Tuned model achieved an additional **~0.69% improvement in R²**
- Demonstrated improved bias–variance tradeoff and generalization

---

## 🚀 Advanced Model: XGBoost
- XGBoost was evaluated as an advanced tree-based model
- Leveraged regularization and efficient boosting
- Achieved **comparable or slightly better performance** than Gradient Boosting
- Used to validate robustness of the modeling approach

---

## 🏆 Final Model Selection
The **tuned Gradient Boosting Regressor** was selected as the final model due to:

- High predictive accuracy  
- Strong generalization performance  
- Stable bias–variance balance  

---

## 📈 Model Performance Summary

| Model | Test R² |
|------|--------|
| Linear Regression | ~0.84 |
| Random Forest | ~0.88 |
| Gradient Boosting (Base) | ~0.89 |
| Gradient Boosting (Tuned) | **~0.895+** |
| XGBoost | ~0.89 – 0.91 |

---

## 🧠 Key Takeaways
- Proper handling of **data leakage** significantly improved model reliability
- Feature engineering played a critical role in performance gains
- Tree-based models effectively captured non-linear salary patterns
- Hyperparameter tuning provided measurable improvements even at high performance levels

---

## 🛠️ Tools & Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn  
- XGBoost  
- Matplotlib / Seaborn  

---

## 📌 Conclusion
This project demonstrates a complete and well-structured machine learning pipeline for salary prediction, emphasizing best practices in preprocessing, ethical feature handling, model evaluation, and optimization. The final model delivers strong predictive performance and is suitable for real-world applications.

---

## 📬 Future Work
- Feature importance and SHAP analysis  
- Cross-validation across multiple random splits  
- Model deployment using Flask or FastAPI  
- Fairness and bias evaluation  

---

**Author:** Vansh Mishra
