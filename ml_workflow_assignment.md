# ML Workflow Assignment

## Task 1

- **Label (Target Variable):**  
  `repeat_purchase_flag`  
  This is the target variable because it represents the outcome we want to predict—whether a customer makes a repeat purchase within 30 days.

- **Data Leakage Column:**  
  `discount_used_on_repeat_order`  
  This column introduces data leakage because it contains information that is only available after the repeat purchase has occurred, which would not be known at prediction time.

---

## Task 2

- **1. Data Cleaning and Exploration (EDA):**  
  This step is necessary to identify missing values, outliers, and understand data distributions, ensuring the model learns from accurate and reliable data.

- **2. Train-Test Split (Validation Strategy):**  
  This step is important to evaluate model performance on unseen data, preventing overfitting and ensuring the model generalizes well in real-world scenarios.
